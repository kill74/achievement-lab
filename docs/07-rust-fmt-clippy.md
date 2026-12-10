# 07 — Rust fmt and clippy checks

Two commands catch most style issues before review:

```bash
cargo fmt --check     # formatting diff, exits non-zero if unformatted
cargo clippy --all-targets -- -D warnings
```

- Run `cargo fmt` (no `--check`) to auto-fix formatting.
- Clippy's lints are warnings by default; `-D warnings` promotes them to
  errors so CI fails on them — decide once, in CI, not per-developer.
- Scope lints in `Cargo.toml` (`[lints.rust]` / `[lints.clippy]`) when a
  whole crate needs an exception, instead of sprinkling `#[allow]`s.

Pair both with `cargo test` in the same CI job: format, lint, then test,
in that order — cheapest failures first.
