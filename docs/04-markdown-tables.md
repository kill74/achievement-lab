# 04 — Markdown tables and links

Tables render only when every row has the same number of cells as the
header — a stray `|` in cell text quietly breaks the whole table.

```markdown
| Command | What it does |
|---|---|
| `git log --oneline` | Compact history, one line per commit |
```

Practical rules:

- Escape literal pipes inside cells as `\|` (or use code spans carefully:
  pipes inside backticks still count in some renderers, so escape anyway).
- Alignment row (`|---|`, `|:---|`, `|---:|`) is optional per column.
- Reference links (`[text][id]` + `[id]: https://…`) keep long URLs out of
  prose and make link-checking one grep away.

Test tables by previewing the PR, not by eyeballing the raw source.
