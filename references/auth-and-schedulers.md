# Authorization & Scheduled Monitoring

## Minimal GCP APIs

```bash
gcloud services enable admin.googleapis.com
gcloud services enable drive.googleapis.com
gcloud services enable sheets.googleapis.com
gcloud services enable gmail.googleapis.com
```

## OAuth Scopes by Tier

| Tier | Scopes | Capabilities |
| :--- | :--- | :--- |
| **Tier A (No DWD, Recommended)** | `admin.reports.audit.readonly`, `drive.readonly` (for Shared Drives with `useDomainAdminAccess`), `spreadsheets`, `gmail.send` | Weekly Drive Audit Log scan, Shared Drive audit, CSV ingestion, review Sheet updates, owner alerts. |
| **Tier A + Approved Remediation** | Add `drive` (Shared Drives admin) | Surgical removal of `domain`/`anyone` permission IDs on approved Shared Drives. |
| **Tier B (Opt-in DWD)** | Service Account DWD with `drive.readonly` (or `drive` for remediation) | Full historical point-in-time scan across every user's My Drive. |

---

## Antigravity Weekly Monitor (`sidecar.json`)

Save as `<configDir>/sidecars/gemini-oversharing-weekly/sidecar.json` (starts disabled until test-run):

```json
{
  "builtin": "schedule",
  "enabled": false,
  "args": [
    "CRON_TZ=Asia/Kolkata 0 9 * * 1",
    "agentapi",
    "new-conversation",
    "--",
    "Use the gemini-oversharing-preflight skill (Workflow 4: Scheduled Weekly Oversharing Guardrail). Load oversharing-policy.yaml, query the last 7 days of Drive Audit Logs for new domain-wide or public links, score P0/P1 risks from metadata only, append new findings to the Oversharing Review Sheet, and send an IT summary. Never modify permissions without explicit human approval."
  ]
}
```

## Gemini Enterprise Weekly Routine

Create a Monday 09:00 Scheduled Routine attached to `SKILL.md`, `references/audit-catalog.md`, and `oversharing-policy.yaml` with read-only Reports API + Sheets MCP connectors approved for the IT Security group.
