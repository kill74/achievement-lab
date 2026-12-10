# 08 — HTTP status codes, the short version

The codes developers actually need to distinguish:

| Code | Meaning | Retryable? |
|---|---|---|
| 400 | Bad request — client sent something invalid | No, fix the request |
| 401 | Unauthenticated — no/invalid credentials | After re-auth |
| 403 | Forbidden — authenticated but not allowed | No, needs permission |
| 404 | Not found | No |
| 409 | Conflict — e.g. duplicate resource | After resolving state |
| 422 | Unprocessable — well-formed but semantically invalid | No, fix the payload |
| 429 | Too many requests | Yes, after backoff / `Retry-After` |
| 5xx | Server error | Usually, with backoff |

Client logic that treats all 4xx alike ("retry everything") turns permanent
errors into slow failures. Retry 429 and 5xx with exponential backoff and
jitter; surface other 4xx to the caller immediately.
