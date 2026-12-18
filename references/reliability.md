# Reliability patterns

## Validate inputs
Check required fields, types, ranges and formats before acting; reject or quarantine bad records.

## Retries with exponential backoff and jitter
Retry only transient errors (timeouts, HTTP 429, 5xx). Wait 1s, 2s, 4s, 8s… plus random jitter;
cap retries (e.g. 5); respect `Retry-After` headers. Never retry validation errors.

```python
import random, time
def with_retry(fn, tries=5, base=1.0):
    for i in range(tries):
        try:
            return fn()
        except TransientError:
            if i == tries - 1:
                raise
            time.sleep(base * 2**i + random.random())
```

## Idempotency
Running the same job twice must not double the effect. Use a unique key per item (invoice number,
message ID), record processed keys, and skip duplicates; use APIs' idempotency keys where offered.

## Logging and alerting
Log start, end, counts processed/skipped/failed and errors with context (no secrets). Alert a human
on failure or on unusual counts (zero records on a normally busy day).

## Dead-letter path
Failed items go to a review folder, sheet or queue with the error, so nothing is silently lost.

## Dry-run mode
A flag that does everything except the final write/send, printing what it would do.
