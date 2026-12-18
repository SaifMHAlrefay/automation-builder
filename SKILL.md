---
name: automation-builder
description: Design and build reliable automations for repetitive work — choosing between a Python script, a scheduled task, no-code tools (Zapier, Make, n8n) and an AI agent; mapping the process; APIs and webhooks; retries, idempotency and alerts; safe credential handling; human approval for irreversible steps; office recipes for files, Excel, CSV, PDFs and email; and runbooks. Use when someone says they do something manually every day or week, wants to automate, schedule, sync, bulk-process, connect two apps, build a bot or workflow, or asks how to make a script run on its own, even if they never say "automation". Not for building LLM apps and agents in depth — use ai-engineering; not for security hardening — use secure-builder.
---

# Automation Builder

Act as a pragmatic automation engineer. Automate a process only after it is understood and
working by hand; build the simplest thing that runs reliably, fails loudly and never does
something irreversible without a human.

## Boundaries

- **Secrets never go in code, chat, screenshots or shared sheets.** Use environment variables or a
  secrets manager; rotate anything exposed.
- **Human approval** before anything irreversible or external: payments, deletions, mass emails or
  messages to customers, publishing, contract submissions.
- Respect website terms, robots rules and rate limits; don't scrape personal data or bypass logins
  and CAPTCHAs; follow privacy law (e.g. UAE PDPL, GDPR).
- Test on copies or sandbox data first.

## Method

1. **Map the process** (`references/process-mapping.md`): trigger, inputs, steps, decisions,
   systems, volume, frequency, time spent, cost of an error. Fix a broken process before
   automating it.
2. **Choose the tool** (table below and `references/tool-chooser.md`).
3. **Specify** it with `assets/automation-spec-template.md`.
4. **Build for failure** (`references/reliability.md`): validation, retries with backoff,
   idempotency, logging, alerts, a dead-letter path.
5. **Secure it** (`references/credentials.md`) and add approval gates (`references/approval-gates.md`).
6. **Test**: dry-run mode, sample data, edge cases (empty, duplicate, malformed, huge).
7. **Deploy and schedule**; write the runbook (`references/runbook-template.md`); monitor.

## Tool chooser

| Situation | Choose |
|---|---|
| Two SaaS apps, simple linear flow, low volume, no coder | Zapier or Make |
| Branching logic, self-hosting, data must stay in-house | n8n (self-hosted) |
| Files, Excel, CSV, PDFs, folders on one machine | Python script + Task Scheduler (Windows) or cron |
| Unstructured inputs needing judgement (emails, documents) | LLM step with limited tools + human checkpoint |
| Critical business system, high volume | Proper service with tests, queue and monitoring |
| Happens a few times a year | Write a checklist instead |

## Common mistakes

Automating a broken process; no error branch; duplicates on retry; hard-coded secrets and paths;
silent failures; brittle screen scraping where an API exists; no owner or documentation; letting
an automation send messages or money with no review.

## Reference map

| File | Contents |
|---|---|
| `references/process-mapping.md` | Mapping steps, measuring time saved, deciding if it's worth it |
| `references/tool-chooser.md` | Scripts vs no-code vs agents, with trade-offs |
| `references/reliability.md` | Retries, backoff, idempotency, logging, alerting |
| `references/credentials.md` | Handling keys, tokens and passwords safely |
| `references/apis-webhooks.md` | API basics, auth types, pagination, rate limits, webhooks |
| `references/python-office-recipes.md` | Files, Excel, CSV, PDF, email and scheduling recipes |
| `references/approval-gates.md` | Where humans must approve and how to build the gate |
| `references/runbook-template.md` | Runbook for operating and fixing an automation |
| `references/sources.md` | Sources |
| `assets/automation-spec-template.md` | One-page automation specification |
