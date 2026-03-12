<!-- docs/skills/python.md -->
# Python Review Rules

REJECT if:
- `type: ignore` without specific error code (use `type: ignore[specific-error]`)
- Bare `except:` or `except Exception:` without re-raise or logging
- Mutable default arguments (`def foo(x: list = [])`)
- `import *` from any module
- Missing type hints on function signatures

PREFER:
- `pathlib.Path` over `os.path`
- f-strings over `.format()` or `%` formatting
- `dataclasses` or `pydantic` models over raw dicts for structured data
- Context managers (`with`) for resource handling
- Explicit `__all__` in public modules
