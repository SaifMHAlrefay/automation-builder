# Choosing a tool

| | Python script | Zapier / Make | n8n | LLM agent |
|---|---|---|---|---|
| Skill needed | Basic coding | None | Low to medium | Medium |
| Cost | Free (own machine) | Per task/operation | Free self-hosted or paid cloud | Per token |
| Best for | Files, data transforms, local apps | SaaS-to-SaaS triggers | Complex flows, privacy | Unstructured, judgement-heavy input |
| Weakness | Needs a machine running and someone to maintain it | Cost grows with volume; vendor limits | Hosting and updates | Unpredictable; needs guardrails and evals |
| Data residency | Local | Vendor cloud | Your server | Model provider |

Guidelines:
- Prefer official APIs and connectors over browser automation.
- Prefer deterministic code over LLMs for anything rule-based; use the LLM only for the step that
  needs language understanding, and validate its output.
- If several people must edit the flow, a visual tool may beat a script.
- For agents and LLM features in depth, see `ai-engineering`.
