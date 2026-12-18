# APIs and webhooks

## API basics
- Methods: GET (read), POST (create), PUT/PATCH (update), DELETE (remove).
- Auth: API key in a header, OAuth 2.0 tokens, or basic auth (avoid where possible).
- Responses: check status codes — 2xx success, 4xx your request is wrong (don't retry, except
  429), 5xx server problem (retry with backoff).
- Pagination: follow `next` cursors or page numbers until empty.
- Rate limits: read the docs and headers; throttle; batch requests where offered.
- Read the API's terms of use.

## Webhooks
The other system calls your URL when something happens.
- Verify signatures (shared secret / HMAC) before trusting the payload.
- Respond quickly (2xx) and process asynchronously.
- Expect duplicates and out-of-order delivery — make handling idempotent.
- Log raw payloads (minus secrets) for debugging.

## Polling vs webhooks
Poll when the source has no webhooks or volume is tiny; use webhooks for near-real-time and to save
API calls.
