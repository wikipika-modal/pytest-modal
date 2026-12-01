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

- **Outside Modal (**`upload`**, default on laptops/CI):** builds/reuses a `debian_slim` image matching your local Python minor version and packages, then uploads the repo on top. Override with `pytest_modal_image`.
- **Inside a Modal sandbox (**`disk`**):** snapshots the current sandbox's filesystem (including build artifacts) and fans shards out from it.
- **Explicit ID (**`--modal-from=sb-...` **or** `im-...`**):** snapshots that sandbox or boots from that image directly; `--modal-workdir` sets the working directory.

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
- `MODAL_*` env vars are alway scrubbed from shards. 

## Configuration

### CLI flags

| Command‑line flag name | Default | What it does |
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

Hooks go in `modal_conf.py` next to the pytest configuration, or wherever you specify.

```python
import modal


def pytest_modal_image(config):  # upload only
    return modal.Image.debian_slim(python_version="3.12").pip_install("pytest==9.2.0", "numpy")


def pytest_modal_sandbox(config):  # keyword arguments for modal.Sandbox.create
    return {"cpu": (0.125, 8), "gpu": "T4"}
```

## Shard semantics

- Session-scoped fixtures set up and tear down once per sandbox. Module-scoped fixtures run once per file
while files stay whole. `PYTEST_MODAL_SHARD` and `PYTEST_MODAL_SHARDS` tell a fixture where it is.
- Coverage: with `--cov`, each shard's data comes back and pytest-cov combines it; the report and
`--cov-fail-under` use the combined result.
- A file skipped as a whole and warnings raised in a sandbox are reported once, as in a plain run.

## Troubleshooting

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

| Suite | Sharding | Plain pytest | pytest-modal |
| --- | --- | ---: | ---: |
| [mpmath](https://github.com/mpmath/mpmath) | Upload, by file (9 shards, cached timings) | 560 s | 156 s |
| mpmath | Upload, by test (42 shards) | 560 s | 40 s |
| mpmath | Disk snapshot, by test (28 shards) | 576 s | 61 s |
| pybind11 | Disk snapshot of a warm build, default shard count | 14–129 s | 5–19 s |

All 2,765 mpmath tests matched their plain pytest outcomes. The pybind11 times are per interpreter, and test counts matched on all six.

## Development

- `pyproject.toml` registers `pytest_modal.plugin` under the `pytest11` entry point.
- `src/pytest_modal/plugin.py`: the controller. `worker.py`: the hooks loaded in each shard, needing only
pytest. `plan.py`: the shard plan. `backends.py`: sandboxes or subprocesses. `hookspecs.py`: the hooks.
- `uv run pytest` drives real pytest runs through `pytester` with the local backend.
- `PYTEST_MODAL_LIVE=1 uv run pytest tests/live` runs against Modal with the active profile: upload,
disk snapshots on both sandbox runtimes, a lost sandbox and a killed controller. The disk tests pass the
profile's token to the one `pytest` command inside their runner sandbox.

## Not done

- `-s` shows output when each test finishes. Interactive debugging (`--pdb`, `--trace`) is unsupported, although there's nothing stopping you from inspecting a sandbox on Modal's dashboard.
- The controller starts about 80 shards per second at maximum...! Probably just needs to scale up.
- Without timing history, auto sharding uses test counts. Grouping by test can hit `--modal-max-shards` on the first run.
- With `--modal-from=ID`, coverage needs source files at matching paths on the controller. Pass project-specific flags via `--modal-args`.
- Dependencies unavailable on Linux package indexes need a custom `pytest_modal_image`.
- Sandboxes run Linux. The controller is tested on Linux and macOS (arm64).
