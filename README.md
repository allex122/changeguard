# ChangeGuard

Deterministic scope-change detector for Jira, built on Atlassian Forge.

ChangeGuard catches scope creep the moment it happens — with rules you can audit, not a black box. On the first panel open it saves the issue as a baseline; on every later open it compares the current issue against that baseline using seven fixed rules (R1–R7): acceptance criteria added, deadline changed, estimate changed, new dependency, new deliverable, priority change, and material description change. Every finding cites the rule, the old value, the new value, and a severity. The client records a decision (approve / request changes / reject) and the new scope becomes the baseline.

- $0 running cost — no paid app, no subscription, no external server
- No data leaves Atlassian — everything is stored in Atlassian Forge Storage
- No AI inference — deterministic rules only

Demo video: https://www.youtube.com/watch?v=orIRu0_DkhQ

Privacy policy: [PRIVACY.md](PRIVACY.md)

Built for Codegeist 2026.
## Try it out

Open this link while signed in to a Jira Cloud site where you are a site admin, then click "Get app":

https://developer.atlassian.com/console/install/d3a58edb-43cb-40a0-8744-cbc1a76c890c?signature=AYABeJ6%2BpJFfLk%2BpdtlRUH28LwcAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucB2ZHhKWVSEFKCbinFpYxX4QAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDH9pGZQJ5gbUWoRVGAIBEIA7qLx7abp4bXfl27xvPkpC183tP8GHBuS9qIEmyy0PCzKKoBjX1q9OKM0GICZM9a4HNosvxRuklEwifbYAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgG50v1O8DCv76jqLOGnC4%2BKAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMFL5Qjk7zHyKp6%2FIOAgEQgDtET%2BCk5U2PYvgHsDGvxxZ7AatNyBfdNOSww2y6IRb15JZMSmCXI2zGRwSgWCSDUaSfx90j3GjgwX6LKAAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEASvcU5TqPHVNzojl17Kyk64AAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAyE%2BOFEOgouvIb3QG8CARCAO9kWBzbuWtx6KR5tATo6nVQmze7xLNuELs9AIohcZYkrkezZEcpABABu19W0ony%2FE9hviFgGG19qHqJSAgAAAAAMAAAQAAAAAAAAAAAAAAAAAElPFUUrpFoGhQ1dYJYBP3j%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADIiYSVCPW6UH0V%2BSyGFS%2Bm3XoYuiUFJf%2FzGDKE6d6OD%2BgxUkC%2F5wsqoChNbGP%2BsK%2Fq6%2Bkj6faiY9iFy0Ls0awB0o28%3D&product=jira
