# 06 — Go error wrapping with `%w`

Return errors with context, but keep the original reachable for checks:

```go
data, err := os.ReadFile(path)
if err != nil {
    return fmt.Errorf("read config %s: %w", path, err)
}
```

- `%w` wraps: callers can use `errors.Is(err, fs.ErrNotExist)` or
  `errors.As(err, &target)` to recover the cause.
- `%v` only formats — the cause is lost. Use `%v` solely at system
  boundaries where nobody will inspect the error programmatically.
- Wrap once per layer with a short lowercase prefix describing the
  operation, not the error itself ("read config", not "failed to read: %w"
  with the same words repeated at every layer).
