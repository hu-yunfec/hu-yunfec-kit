# hu-yunfec-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m hu_yunfec_kit.cli --help
```

```python
from hu_yunfec_kit.core import HuYunfecTool

tool = HuYunfecTool()
print(tool)
```

## Layout

```
hu_yunfec_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 hu-yunfec
