# 09 — Safe SQL upserts (PostgreSQL)

`INSERT … ON CONFLICT` makes "insert or update" atomic — no
check-then-insert race:

```sql
INSERT INTO settings (key, value, updated_at)
VALUES ($1, $2, now())
ON CONFLICT (key) DO UPDATE
SET value = EXCLUDED.value,
    updated_at = EXCLUDED.updated_at;
```

Requirements and caveats:

- The conflict target must match a unique index or constraint.
- `EXCLUDED` refers to the row you tried to insert.
- For "keep existing on conflict", use `DO NOTHING` and inspect the
  affected-row count to know which branch happened.
- Inside a transaction, a constraint violation still aborts the statement;
  `ON CONFLICT` handles it without poisoning the transaction.
