# 02 — Commit messages that explain themselves

A commit subject should answer "what changed" in one line; the body answers
"why" — the part a diff cannot show six months later.

```text
fix: stop retry loop from spinning on malformed responses

The server can return a 200 with an empty body while it warms up.
Treat that as retryable for up to 3 attempts instead of failing the
whole sync on the first empty response.
```

Conventions worth keeping:

- Imperative mood: "Add X", not "Added X" or "Adds X".
- Prefix by kind when your team uses it: `feat:`, `fix:`, `docs:`, `test:`.
- One logical change per commit — if the subject needs the word "and",
  split it.
- Link the issue/PR in the body (`Refs #123`), don't bury it in the subject.

Future-you reading `git log --oneline -20` should reconstruct the story
without opening a single diff.
