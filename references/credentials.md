# Credentials

- Store secrets in environment variables, the OS keychain/credential manager, or a secrets manager;
  load them at runtime. Never commit `.env` files; add them to `.gitignore`.
- Least privilege: read-only tokens where possible; separate keys per automation; restrict scopes
  and IP ranges.
- Prefer OAuth over passwords; use service accounts for unattended jobs.
- Rotate keys periodically and immediately if exposed (rotation, not deletion, is the fix).
- Don't paste keys into chats, tickets or AI tools; redact them in logs and screenshots.
- No-code tools: use their built-in credential stores; review which apps are connected.
- For deeper security guidance see `secure-builder`.
