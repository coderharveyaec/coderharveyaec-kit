# coderharveyaec-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m coderharveyaec_kit.cli --help
```

```python
from coderharveyaec_kit.core import CoderharveyaecTool

tool = CoderharveyaecTool()
print(tool)
```

## Layout

```
coderharveyaec_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 coderharveyaec
