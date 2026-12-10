# 03 — Shell scripts that fail loudly

Start non-trivial scripts with strict mode so a failed command stops the
script instead of letting it blunder on:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

What each flag buys you:

- `-e` — exit on the first failing command.
- `-u` — treat unset variables as errors (catches typos in names).
- `pipefail` — a pipeline fails if *any* stage fails, not just the last
  (`false | true` is an error).

Two gotchas: `-e` is suppressed inside conditions and `&&`/`||` lists, and
`set -u` will bite on `$1` in scripts called without arguments — use
`${1:-default}` when an argument is optional.
