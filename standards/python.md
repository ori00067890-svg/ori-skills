# Python standards

The project's Python version and tools win. In a new project use `pyproject.toml`, `ruff` and `pytest`.

## Code
- Type hints on public functions. Do not use `Any` to silence the checker.
- Structured data is a `dataclass` or a typed model, not a dictionary passed around.
- `pathlib` for paths. `with` for files, locks and connections. Always pass `encoding=` for text.
- Catch specific exceptions. No bare `except:`, and no `except Exception` that hides the cause. Re-raise with `from`.
- No mutable default arguments, no `import *`, no work at import time.
- `logging` in libraries and services. `print` only for a command's real output.
- Large files are read as a stream, not loaded whole.
- Datetimes carry a timezone.

## Command line tools
- `argparse`, unless the project already uses something else. Logic lives in functions that tests can call, and `main()` only connects them.
- Results go to stdout, messages to stderr, and failure exits with a non-zero code.

## Security
- `subprocess.run([...], check=True, timeout=...)` with a list. Never `shell=True` with input in it.
- No `eval`, `exec`, `pickle` or `yaml.load` on untrusted data. Use `json` or `yaml.safe_load`.
- `secrets`, not `random`, for tokens. SQL goes through parameters. HTTP calls have `timeout=`.
- `assert` is for tests, not for checking input: it disappears with `-O`.
- Unpack archives with a safe filter, for example `tar.extractall(path, filter="data")`.

## Tests
- `pytest` with plain `assert`, `tmp_path` for files, `monkeypatch` for the environment, `parametrize` for tables of cases.
- Replace only the outside world, such as network and time, not your own functions.
