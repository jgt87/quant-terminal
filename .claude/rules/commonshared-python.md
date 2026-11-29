---
paths:
  - "**/*.py"
  - "pyproject.toml"
---
<!-- managed by __CommonShared/rules/stack/python.md; sha256:f89783e71a52e931; edit it there, put project rules in project-*.md -->
# Python rules

Shared defaults from CommonShared. The project's own `.claude/rules/project-*.md`, AGENTS.md,
DESIGN.md and PRODUCT.md win on conflict.

## Running
- Run repo tools and anything that reads downloaded or captured files with `python -I` (no script-dir or cwd imports). (docs/16 §5)
- Develop in `.venv`: `python -m venv .venv`, then `<venv python> -m pip install -e .[dev]` (`.venv/Scripts/python` on Windows, `.venv/bin/python` elsewhere). (docs/05 §1)
- Call tools as modules through the venv's interpreter (`python -m pytest`, `python -m pip`), never a bare global script. (docs/04 §1)
- Read JSON other tools may have written with `encoding="utf-8-sig"`; a PS 5.1 BOM broke `json.load`. (L-WIN)
- On Windows: stop the real `python.exe`, not the venv launcher: `kill` on the launcher left the child running. (L-WIN)

## CLI shape
- Entry point in `[project.scripts]`; `cli.py` holds commands and I/O, `core.py` pure logic. (docs/05 §1)
- One version carrier: `__version__` in `src/<pkg>/__init__.py`, read by pyproject `dynamic = ["version"]`. (docs/05 §6, L-GIT)
- Errors print one line to a stderr console and exit 1, no traceback; detail behind `--debug`. (L-UI)
- Ship a `doctor` command that prints version, Python version and app home. (docs/04 §3)
- Every command with side effects has `--dry-run`; a run that costs money needs `--yes`. (docs/05 §5)
- Resolve the app home from an `<APP>_HOME` env var with a per-user data-dir default (`%LOCALAPPDATA%` on Windows), so tests can move it. (docs/04 §3)

## Tests
- `conftest.py` has an autouse fixture pointing the app home at `tmp_path`; no test touches real user data. (docs/04 §3)
- Mark network tests `network` and set `addopts = "-m 'not network'"` in `[tool.pytest.ini_options]`. (docs/04 §3)
- Run `python -m pytest -q`; one file: `python -m pytest -q tests/test_core.py`. (docs/04 §1)

## Data and runtime
- Store naive UTC datetimes in SQLite; tz-aware values do not round-trip. (L-DATA)
- pandas resamples on absolute time after `tz_convert`: bin on naive local time with a pinned origin, and test DST. (L-DATA)
- In ctypes, set `restype` and `argtypes` for HWND calls; `c_int` truncates 64-bit handles. (L-WIN)
- Set `PYTHONUNBUFFERED=1` in containers, or logs arrive late. (L-DEPLOY)

## PyInstaller and release
- Keep state beside the exe or in the per-user data dir, never under `sys._MEIPASS`. (L-WIN)
- List the hidden imports a framework needs (uvicorn's) in the committed `.spec`. (L-WIN)
- Ship the exe as a release asset with SHA256SUMS, never in git. (L-GIT)
- The release workflow refuses a tag that differs from `__version__`. (docs/05 §6, docs/04 §5)

## Gitignore
- Ignore bytecode with `*.py[co]`; `*.py[cod]` also matches `.pyd`, compiled modules a bundled runtime loads. (docs/11 §3)
- Anchor `/.venv/`, `/venv/`, `/build/`, `/dist/` so a bundled stdlib's `Lib/venv/` stays tracked. (docs/11 §3)
- Also ignore `__pycache__/`, `.pytest_cache/`, `*.egg-info/`; prove a pattern with `git check-ignore -v`. (docs/11 §2, §3)
