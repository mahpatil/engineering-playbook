# Python Standards

Extends `01-general-coding-standards.md`. Applies to agent code too.

## Tooling

- Python version pinned; dependencies pinned in a lock file.
- Formatter and linter (Ruff or equivalent), type checker (mypy or pyright, strict on new code), pytest.
- Complexity enforced via linter: McCabe ≤ 10, `max-args` 4, `max-statements` 40, cognitive complexity ≤ 15 where supported.

## Rules

- Module header docstring first line: `Purpose: ...`. One public concept per module.
- Type hints on all public functions. Use dataclasses or Pydantic models for contracts, not loose dicts.
- Prefer module-level functions over nested functions. Use `functools.partial` or named functions instead of closures when practical. Keep nested functions where a framework decorator or registration requires them.
- No mutable default arguments. No bare `except`. No `from x import *`.
- Use context managers for resources (files, connections, locks). Use `asyncio` timeouts and cancellation correctly; never block the event loop with sync I/O.
- Parameterised SQL only (driver placeholders). No f-strings in queries.
- `logging` with structured, allowlisted fields. No `print` in production code.
- Settings via a typed settings class, validated at startup.
- Tests mirror source layout; use fixtures for synthetic data; mark live tests with a marker that is off by default.
- Packages: `__init__.py` exports only the intended public surface.
