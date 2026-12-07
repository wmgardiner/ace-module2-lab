# Module 2 Lab Quick Notes

- Start with `lab/README.md` for step-by-step instructions.
- Run `.github/workflows/wif-auth-test.yml` before triggering the full CodeMender pipeline.
- Keep local credentials and WIF audience values in `*.local.txt` (gitignored).

## Guardrail Severity Gates
- **CRITICAL / HIGH:** Blocks deployment and opens an automated CodeMender fix PR.
- **MEDIUM / LOW:** Logged in triage report for follow-up without blocking release.

## WIF Verification Steps
1. Trigger `.github/workflows/wif-auth-test.yml` via workflow_dispatch.
2. Confirm the OIDC token exchange succeeds against your GCP Workload Identity Pool.
