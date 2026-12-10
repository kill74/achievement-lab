# 11 — Finding the bad commit with git bisect

When a bug appeared somewhere in history, binary-search it:

```bash
git bisect start
git bisect bad HEAD                 # current code is broken
git bisect good v1.2.0              # this tag was fine
# GitHub checks out a midpoint commit; test, then:
git bisect good   # bug absent here
git bisect bad    # bug present here
# repeat until GitHub names the first bad commit
git bisect reset
```

Tips:

- Automate the verdict: `git bisect run ./test.sh` where the script exits
  0 = good, 1 = bad, 125 = skip (untestable commit).
- Bisect works on unmerged experimental branches too — anything with a
  known-good and known-bad commit.
- `git bisect visualize` (or `gitk`) shows the search narrowing in
  history order.
