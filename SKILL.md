---
name: gemini-oversharing-preflight
description: Audit and remediate internal Google Drive oversharing before rolling out Gemini in Google Workspace. Finds domain-wide links (Anyone in org with the link), broad Shared Drives, and sensitive HR/Finance/Legal folders using Google Workspace MCP, Admin SDK Reports API, and Drive API, with staged owner-review batches and human approval gates.
---

# Pre-Gemini Data Exposure & Oversharing Preflight

Use this skill when a Google Workspace administrator wants to:
- Audit internal Google Drive oversharing ("Anyone in the organization with the link", overly broad Shared Drives, or stale public links) **before** enabling or expanding Gemini in Google Workspace.
- Rank exposed files and folders by blast radius (sensitivity keywords, audience scope, external vs domain-wide access).
- Generate owner-review batches and staged remediation plans with human-in-the-loop approval gates.
- Run a recurring weekly oversharing sweep in **Antigravity** or **Gemini Enterprise**.

Reference files bundled with this skill:
- `references/audit-catalog.md`: Exact Google Drive API, Admin SDK Reports API, and `gws` / GAM7 discovery queries, blast-radius scoring rubric, and safe remediation steps.
- `references/auth-and-schedulers.md`: Least-privilege scopes (Tier A Audit-Log-only No-DWD vs Tier B Full Drive Permission Scan) plus Antigravity and Gemini Enterprise scheduled job configs.
- `templates/oversharing-policy.example.yaml`: Commented policy file with sensitivity keywords, excluded folders/OUs, blast-radius thresholds, and approval rules.
- `templates/oversharing-review-sheet.csv`: Importable Google Sheet template for tracking flagged files, owner notifications, and remediation status.

---

## Hard Safety Guardrails (Never Bypass)

1. **Never remove or downgrade Drive permissions without explicit human confirmation** (or an explicit `approved_by` sign-off in the review Sheet for that row). Breaking a link on a genuine company-wide handbook or live form disrupts the business.
2. **Always respect `exclude_shared_drives`, `exclude_folder_ids`, and `exclude_owners`** from `oversharing-policy.yaml` (for example: Company Wiki, IT Helpdesk, Public Brand Assets).
3. **Never read or log the actual body content of sensitive files** (payroll, HR, legal contracts). Classify risk strictly from file metadata (title, path, Shared Drive name, owner, permission type, Drive Labels, last modified date).
4. **Dry-run first.** Every new setup starts with `safety.dry_run: true` and produces a read-only Exposure Report before any owner email or permission edit is sent.
5. **Be transparent about API boundaries.** Admin SDK Reports API (`activities.list` with `applicationName=drive`) works with Tier A Admin OAuth (no DWD) and catches recent sharing events, while a full historical point-in-time scan of every user's My Drive permissions requires either a Drive Audit / Security Investigation Tool CSV export or Tier B Drive API read scope. Never pretend a partial scan is a full tenant inventory.

---

## Workflow 1: Policy Setup & Scope Selection

1. Ask the admin 4 concise questions:
   - **Scan source:**
     - `audit_logs_and_shared_drives` (Tier A, No DWD, recommended starting point): Scans Shared Drives + Admin SDK Drive Audit Logs (`change_user_access`, `change_document_visibility`) + optional Admin Console Security Investigation Tool CSV export.
     - `full_drive_scan` (Tier B, read-only Drive scope via DWD or GAM/Export): Full point-in-time scan of My Drive + Shared Drives for `type: domain` and `type: anyone` permissions.
   - **High-sensitivity keywords to prioritize:** Default includes `payroll`, `salary`, `compensation`, `board`, `m&a`, `acquisition`, `layoff`, `termination`, `credential`, `password`, `api-key`, `contract`, `nda`, `ssn`, `pan`, `tax`, `audit`. Customize for the org.
   - **Known-safe exclusions:** List company-wide Shared Drives (for example `Company Handbook`, `Marketing Brand Kit`) that are intentionally `domain`-readable.
   - **Remediation style:**
     - `owner_review_first` (Default): Notify file owners via email/Sheet with a 7-day grace period before IT tightens links.
     - `it_immediate_lockdown`: Queue P0 critical exposures (for example `payroll` or `credentials` shared to `anyone` or `domain`) for immediate IT approval and removal.
2. Write `oversharing-policy.yaml` from `templates/oversharing-policy.example.yaml`.
3. Output the minimal GCP APIs and OAuth scopes from `references/auth-and-schedulers.md`.

---

## Workflow 2: Pre-Gemini Blast-Radius Audit (Read-Only)

1. Load `oversharing-policy.yaml` and ingest findings from the configured source (Drive Audit Logs via `gws` / Admin SDK MCP, Shared Drives permissions, or an exported Drive exposure CSV).
2. Filter out excluded Shared Drives, folders, and owners.
3. Score every exposed file/folder into 3 tiers:
   - **P0 (Critical - Fix Before Gemini Rollout):** Sensitivity keyword match OR `Confidential`/`Restricted` Drive Label combined with `anyone` (public) or `domain` (all-company) link, or external personal-email (`@gmail.com`) edit/view access.
   - **P1 (High - Owner Review):** Broad `domain` or `anyone` link on active files (modified in last 180 days) outside excluded company-wide drives, or Shared Drives where an all-staff group has `organizer`/`fileOrganizer` access.
   - **P2 (Medium - Hygiene):** Stale `domain` links on files untouched for 180+ days.
4. Write findings to the `Oversharing Review` Google Sheet (`templates/oversharing-review-sheet.csv`) and produce an Executive Readiness Summary:
   - Total P0 / P1 / P2 exposures, top 10 highest-risk folders/Shared Drives, and a clear **Go / Hold** recommendation for expanding Gemini licenses.

---

## Workflow 3: Staged Remediation & Owner Notification (Approval-Gated)

1. Present the P0/P1 batch to IT and wait for explicit approval.
2. For rows approved for `owner_review`: draft or send concise owner emails listing only that owner's flagged files and asking them to confirm whether each link can be restricted to named collaborators.
3. For rows explicitly approved by IT (`remediation_action: restrict_to_named` or `remove_domain_link`):
   - Remove only the broad `domain` or `anyone` permission ID (`permissions.delete`), preserving named collaborator permissions so active teamwork does not break.
   - Never delete files.
4. Log every change in the review Sheet with timestamp, permission ID removed, and approver.

---

## Workflow 4: Scheduled Weekly Oversharing Guardrail

When run weekly via Antigravity or Gemini Enterprise:
1. Query the last 7 days of Drive Audit Logs (`applicationName=drive`, events `change_document_visibility`, `change_document_access_scope`, `change_user_access`) for newly created `domain` or `anyone` links.
2. Score new exposures against `oversharing-policy.yaml`.
3. Append any new P0/P1 items to the `Oversharing Review` Sheet and alert IT. Never auto-remove permissions during a scheduled run without approval.
