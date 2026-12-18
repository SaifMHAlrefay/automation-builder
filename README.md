# Automation Builder

**Turn repetitive work into reliable automations — scripts, no-code tools or agents — with retries, idempotency, safe credentials and human approval gates.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(Automation). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

## What's inside

```
automation-builder/
├── SKILL.md        # when to use it, method, rules (loaded first)
├── assets/         # templates
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/apis-webhooks.md` | APIs and webhooks |
| `references/approval-gates.md` | Approval gates |
| `references/credentials.md` | Credentials |
| `references/process-mapping.md` | Process mapping |
| `references/python-office-recipes.md` | Python office recipes (standard library unless noted) |
| `references/reliability.md` | Reliability patterns |
| `references/runbook-template.md` | Runbook |
| `references/sources.md` | Sources |
| `references/tool-chooser.md` | Choosing a tool |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/automation-builder ~/.claude/skills/automation-builder
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/automation-builder .claude/skills/automation-builder
```

**Claude.ai / Claude desktop app**: download [`dist/automation-builder.skill`](dist/automation-builder.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> I rename and file 50 invoices every week — automate it.

> Should I use Zapier, Make or n8n for this?

> Make my Python script run every morning on Windows.

> Connect form submissions to a Google Sheet and email me.

> Write a spec and runbook for this workflow.

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
