# 01 — Co-authored-by trailers

Credit every contributor on a commit, not just the person who pressed enter:

```bash
git commit -m "Add retry with backoff" \
  -m "Co-authored-by: Jane Doe <jane@example.com>"
```

Rules that matter:

- The trailer goes in its own paragraph at the end of the message
  (a second `-m` does this for you).
- Use an email linked to the contributor's GitHub account so the avatar
  and attribution resolve; `<id>+<username>@users.noreply.github.com` works.
- On squash-merge, GitHub preserves co-author lines if they were on the
  commits being squashed — check the final message before confirming.

Why bother: pair-programming sessions, AI-assisted commits, and cherry-picked
fixes all stay attributable in `git blame` years later.
