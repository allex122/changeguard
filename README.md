# ChangeGuard

Deterministic scope-change detector for Jira, built on Atlassian Forge.

ChangeGuard catches scope creep the moment it happens — with rules you can audit, not a black box. On the first panel open it saves the issue as a baseline; on every later open it compares the current issue against that baseline using seven fixed rules (R1–R7): acceptance criteria added, deadline changed, estimate changed, new dependency, new deliverable, priority change, and material description change. Every finding cites the rule, the old value, the new value, and a severity. The client records a decision (approve / request changes / reject) and the new scope becomes the baseline.

- $0 running cost — no paid app, no subscription, no external server
- No data leaves Atlassian — everything is stored in Atlassian Forge Storage
- No AI inference — deterministic rules only

Demo video: https://www.youtube.com/watch?v=orIRu0_DkhQ

Privacy policy: [PRIVACY.md](PRIVACY.md)

Built for Codegeist 2026.
