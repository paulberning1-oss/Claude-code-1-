# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Setup (once)
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

# Run all tests
pytest

# Run a single test file
pytest tests/test_foo.py

# Run a single test
pytest tests/test_foo.py::test_bar

# Lint
ruff check .

# Auto-fix lint issues
ruff check --fix .

# Type check
mypy src/
```

## Architecture

- `src/` — application source code
- `tests/` — pytest test suite mirroring the `src/` structure

Dependencies are declared in `pyproject.toml`. Dev dependencies (pytest, ruff, mypy) are in the `[project.optional-dependencies] dev` group.

## Conventions

- Python 3.11+, strict mypy.
- Formatter/linter: `ruff` (line length 88, rules E/F/I/UP).
- Tests live in `tests/` and mirror the module path in `src/`.
