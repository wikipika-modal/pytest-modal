# pytest-modal

Run a pytest session's tests across [Modal](https://modal.com) sandboxes with `--modal`. Useful for CI and remote-exec workflows I reckon.  
  
Currently in alpha!

## Quickstart

- Python 3.10+ 
- [Modal account](https://modal.com/signup)

```
pip install pytest-modal
modal setup
pytest --modal
```

The first run builds a fresh image from the environment.

Sample output:

```
$ pytest --modal
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0
modal: modal backend
rootdir: /home/you/project
plugins: modal-0.0.1, anyio-4.16.0
collected 20 items
modal: preparing the image the shards start from
modal: app ap-...
....................                                                     [100%]
modal: 4 shards, 7.1s wall, 20.0s of tests, start 5.7s, shards up in 1.7s (slowest 1.8s), app ap-...
modal: test_b.py took 5.0s of the 7.1s; --modal-group-by=test would split its tests over sandboxes
============================= 20 passed in 13.03s ==============================
```

`pytest --modal --modal-backend=local` shards over local subprocesses  
instead (skips Modal account requirement). 

Some more flags below:

```
--modal-shards=8              # exact shard count
--modal-max-shards=8          # cap auto concurrency
--modal-group-by=test         # split inside files too
--modal-collect=local|remote  # discover tests locally or in a sandbox
--modal-backend=local         # subprocesses instead of sandboxes
```

## Implementation

1. `pytest` becomes Modal controller - lists tests and shards accordingly
2. `--modal-group-by=test` allows by-test sharding (default is per-file)
   1. `xdist_group`s stay together
   2. shards run tests in serial order
3. A Modal Sandbox is spawned per-shard from a cached image or filesystem snapshot.
   1. Test results are written in JSON to stdout.
4. `pytest` controller feeds reports to downstream hooks.
   1. terminal reporter, junitxml, pytest-cov and other reporting plugins work as expected

### Caching

- **Outside Modal (`upload`, default on laptops/CI):** builds/reuses a `debian_slim` image matching your local Python minor version and packages, then uploads the repo on top. Override with `pytest_modal_image`.
- **Inside a Modal sandbox (`disk`):** snapshots the current sandbox's filesystem (including build artifacts) and fans shards out from it.
- **Explicit ID (`--modal-from=sb-...` or `im-...`):** snapshots that sandbox or boots from that image directly; `--modal-workdir` sets the working directory.

### Weighting

- `--modal-shards=auto` collects job history automatically from `.pytest_cache` and weighs by number of tests first (if bootstrapping), else by wall time per test.
- Weights are also synced to the `pytest-modal` Modal Dict so ephemeral CI runners stay warm across runs.

### Modal-side Deployments

- Instantiates an ephemeral app called `pytest-modal` (or override `--modal-app`)
- Sandboxes are tagged `pytest-modal=<app name>` and `pytest-modal-shard=<modalN or collect>`
- Dict of shard weights has 7d TTL.

### CI & Credentials

- Locally, `modal setup` is enough.
- In CI, set `MODAL_TOKEN_ID`, `MODAL_TOKEN_SECRET`, and `MODAL_ENVIRONMENT` using a [service user](https://modal.com/docs/guide/service-users) with the Contributor role on a dedicated environment.
- Shards never inherit `MODAL_*` env vars, so test code cannot read the token.

## Configuration

### CLI flags

| Flag | Default | What it does |
| --- | --- | --- |
| `--modal` | off | Run tests sharded across Modal sandboxes. |
| `--modal-shards` | `auto` | Exact number of shards (`N`), or `auto` to size from past test timings. Explicit `N` is not capped by `--modal-max-shards`. |
| `--modal-max-shards` | `1024` (`64` on `local`) | Upper bound on shard count when `--modal-shards=auto`. |
| `--modal-group-by` | `file` | `file` keeps each test file in one shard; `test` splits individual tests across shards. |
| `--modal-collect` | `local` (`remote` for `--modal-from=ID`) | `local` discovers tests in the controller process; `remote` discovers them in a sandbox (no local `conftest.py` or test imports). |
| `--modal-from` | `auto` | Where shards get the project: `upload` (build image + upload repo), `disk` (snapshot current sandbox), `auto` (`disk` inside a sandbox, else `upload`), or a sandbox/image ID (`sb-...` / `im-...`). |
| `--modal-workdir` | image `WORKDIR` | Working directory inside shards when using `--modal-from=sb-...` or `im-...`. |
| `--modal-retries` | `2` | Retries for a shard whose sandbox fails before running any tests. |
| `--modal-args` | `""` | Extra pytest arguments passed only to shards (for custom `conftest.py` flags when using `--modal-collect=remote`). |
| `--modal-backend` | `modal` | `modal` runs shards in Modal sandboxes; `local` runs them as local subprocesses (no Modal account needed). |
| `--modal-app` | `pytest-modal` | Name of the ephemeral Modal app created for the run. |

### `pytest.ini` / `pyproject.toml` options

| Option | Default | What it does |
| --- | --- | --- |
| `modal_conf` | `modal_conf.py` | Path to the controller-only hooks file (`pytest_modal_image`, `pytest_modal_sandbox`). |
| `modal_isolate` | empty | List of lines of glob patterns; files on the same line run together in a dedicated shard (for undeclared order dependencies). |
| `modal_python` | `python` (current interpreter in `disk`/`local` mode) | Python executable invoked inside shards. |
| `modal_project` | git `origin` URL (else root dir name) | Key for storing per-test timing weights in the `pytest-modal` Modal Dict. |
| `modal_timeout` | `3600` | Max lifetime in seconds for each sandbox (and disk snapshot TTL). |
| `modal_start_timeout` | `300` | Max seconds a shard may take to start before it is replaced. |

Hooks go in `modal_conf.py` next to the pytest configuration. Only the controller loads it, so it can
import `modal`:

```python
import modal


def pytest_modal_image(config):  # upload only
    return modal.Image.debian_slim(python_version="3.12").pip_install("pytest==9.2.0", "numpy")


def pytest_modal_sandbox(config):  # keyword arguments for modal.Sandbox.create
    return {"cpu": (0.125, 8), "gpu": "T4"}
```

## What a shard changes for the tests

- Session-scoped fixtures set up and tear down once per sandbox. Module-scoped fixtures run once per file
while files stay whole. `PYTEST_MODAL_SHARD` and `PYTEST_MODAL_SHARDS` tell a fixture where it is.
- Coverage: with `--cov`, each shard's data comes back and pytest-cov combines it; the report and
`--cov-fail-under` use the combined result.
- A file skipped as a whole and warnings raised in a sandbox are reported once, as in a plain run.

## When something goes wrong

| Event | Result |
| --- | --- |
| A sandbox dies while running a test | That test fails with the sandbox's last output; the rest of the shard runs in a new sandbox |
| A sandbox dies or fails to start before running anything | The shard is retried, `--modal-retries` times |
| Modal has no room for another sandbox (a limit on how many the workspace runs) | The shard waits, using no retry, and starts when a sandbox of the run ends |
| A sandbox does not start within `modal_start_timeout`, or its first start takes ten times as long as most of the run's and more than 15 s | It is replaced |
| A shard does not collect a test the controller listed | That test is an error |
| The controller is interrupted or terminated | It stops its sandboxes |
| The controller is killed outright | Modal stops the run's app and its sandboxes when the heartbeat lapses (about 3 minutes) |
| No Modal credentials, Modal cannot be reached, or the options do not fit | A usage error before anything is collected, no traceback |
| The shards run another pytest version than the controller | A usage error naming both |
| A shard cannot import a file the controller listed | That file's tests are errors; the shard runs its others |

## Measured

`pytest example --modal`: 28 tests holding 24.2 s of test time, from a cloud VM, one run each.

| Shards | Wall |
| --- | --- |
| 5 (one per file), image not yet built | 14.3 s |
| 5 (one per file) | 7.8 s |
| 25 (`--modal-group-by=test`) | 4.7 s |

[mpmath](https://github.com/mpmath/mpmath)'s suite (2,765 tests with its doctests; pure Python; needs
hypothesis, pexpect, ipython and pytest-timeout), with no configuration for this plugin. Plain pytest takes
560 s on the same cloud VM and 576 s in a sandbox. One run each:

| Where the shards get the project | Run | Shards | Wall |
| --- | --- | --- | --- |
| Upload | first: no weights, image built (11 s) | 4 | 210 s |
| Upload | later: kept weights | 9 | 156 s |
| Upload | `--modal-group-by=test` | 42 | 40 s |
| Disk, pytest inside a runner sandbox | first | 4 | 232 s |
| Disk | later | 8 | 192 s |
| Disk | `--modal-group-by=test` | 28 | 61 s |
| `--modal-from=<sandbox id>`, pytest outside it | `--modal-group-by=test` | 64 | 44 s |

In each row every test has the outcome it has in a plain run (the junit files compared test by test), also
with `--modal-collect=remote`, `--cov`, `-k`, `-x`, `--lf` and a failing test. With files kept whole the
run is as long as the suite's longest file, 136 s here, which is why `--modal-group-by=test` is four times
faster. Coverage came to the same 21,845 statements; 5 lines differed, all reached only by tests that draw
unseeded random numbers.

The same suite with `--modal-group-by=test` and the shard count given, up to a sandbox for each test. One
test of 44 s bounds every one of these runs (31 to 53 s), so the columns are what the count changes. Upload;
a disk snapshot gives much the same.

| Shards | A shard is up in (median) | The last one is up after | Controller CPU | Sandbox-seconds |
| --- | --- | --- | --- | --- |
| 64 | 1.3 s | 4.3 s | 2.9 s | 1,158 |
| 128 | 1.3 s | 2.7 s | 3.4 s | 1,424 |
| 256 | 1.4 s | 3.7 s | 4.7 s | 2,001 |
| 512 | 1.6 s | 5.2 s | 6.8 s | 2,603 |
| 1,024 | 1.8 s | 13.9 s | 12.0 s | 4,643 |
| 2,765 (one per test) | 2.0 s | 30.4 s | 30.8 s | 9,699 |

Every run reports what a plain run does, test by test, with no shard restarted and nothing refused by
Modal. The controller starts about 80 shards a second on one core, so past a few hundred the later ones
wait for their turn. A shard costs 3 to 5 s besides its tests, which is why sandbox-seconds grow with the
count. The controller keeps a thread and about 0.4 MB for each shard: 1.1 GB at 2,765.

pybind11's pytest suite (1,138 to 1,483 tests on each of six interpreters, C++ modules built in a runner
sandbox, shards from its disk, `--modal-collect=remote`, default shard count): every row reports the same
counts as a plain run. With a warm build the six rows finish in 15 to 21 s; a row's pytest step takes 5 to
19 s where a plain run takes 14 to 129 s.

## Development

- `pyproject.toml` registers `pytest_modal.plugin` under the `pytest11` entry point.
- `src/pytest_modal/plugin.py`: the controller. `worker.py`: the hooks loaded in each shard, needing only
pytest. `plan.py`: the shard plan. `backends.py`: sandboxes or subprocesses. `hookspecs.py`: the hooks.
- `uv run pytest` drives real pytest runs through `pytester` with the local backend.
- `PYTEST_MODAL_LIVE=1 uv run pytest tests/live` runs against Modal with the active profile: upload,
disk snapshots on both sandbox runtimes, a lost sandbox and a killed controller. The disk tests pass the
profile's token to the one `pytest` command inside their runner sandbox.

## Not done

- With `-s`, what a test wrote is shown when that test finishes, not while it runs. `--pdb` and `--trace`
are refused: there is no terminal where the test runs.
- The controller is one process with a thread per shard and starts about 80 shards a second. Starting a
thousand in a second or two would take sandboxes driven from several processes.
- On a first run, with no weights, the auto shard count counts tests: a file holding half the tests gets
half the weight whatever it costs, and with `--modal-group-by=test` it asks for a sandbox for each test,
up to `--modal-max-shards`. Later runs plan from what the tests took.
- A shard collects the whole of each file it has a test from.
- With `--modal-from=ID` the controller has none of the project, so `--cov` reports need the sources at the
same paths where it runs, and options a plugin of the project defines go through `--modal-args`.
- The default image cannot mirror what an index does not have for Linux; such environments need the
`pytest_modal_image` hook.
- The controller is tested on Linux and on macOS (arm64), not on Windows; sandboxes are Linux.
