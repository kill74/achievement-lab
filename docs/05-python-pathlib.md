# 05 — Python pathlib recipes

`pathlib` replaces most `os.path` string juggling:

```python
from pathlib import Path

root = Path("data")
md_files = sorted(root.rglob("*.md"))          # recursive glob
for p in md_files:
    text = p.read_text(encoding="utf-8")
p.write_text(text.upper(), encoding="utf-8")   # always pin encoding
```

Recipes that come up constantly:

- `p.parent` / `p.name` / `p.stem` / `p.suffix` — split a path.
- `p.with_suffix(".bak")` — derive a sibling path.
- `root / "sub" / name` — join without `os.path.join`.
- `p.exists()`, `p.is_dir()`, `p.stat().st_mtime` — metadata checks.

Always pass `encoding=` explicitly to `read_text`/`write_text`: the default
is locale-dependent and is a classic works-on-my-machine bug.
