# Pre-Gemini Data Exposure & Oversharing Preflight (Open-Source Agent Skill)

**Run a Gemini for Google Workspace readiness audit and fix internal Google Drive oversharing before expanding licenses.** This open-source Agent Skill uses **Google Workspace MCP**, the **Google Admin SDK Reports API** (`Drive log events`), and the **Drive API (`gws` CLI)** to find legacy access debt, "Anyone in the organization with the link" files, broad Shared Drives, and sensitive HR/Finance/Legal exposures, then guides staged owner review and permission lockdown.

Works with **Antigravity**, **Gemini Enterprise**, **Claude Code**, **Codex**, and **Gemini CLI**.

Web guide and full setup reference: [thecloudbrief.com/skills/gemini-oversharing-preflight](https://thecloudbrief.com/skills/gemini-oversharing-preflight)

---

## Why Internal Oversharing Is the #1 Pre-Gemini Security Risk

Gemini in Google Workspace respects existing Google Drive permissions. That means it never breaks access controls, **but it makes every over-shared file instantly discoverable**. If a payroll spreadsheet, board deck, M&A folder, or layoff plan was accidentally shared with "Anyone in the organization with the link" two years ago, employees rarely stumbled across it in manual search. Once Gemini is enabled, a single natural-language prompt can surface it in seconds.

This skill gives Workspace admins a repeatable, metadata-only preflight audit (never reading file contents) to find and fix P0 exposures *before* turning on or expanding Gemini licenses.

---

## What This Skill Audits and Automates

| Check / Capability | Data Source / Google API | Auth Tier |
| :--- | :--- | :--- |
| Recent `domain` and `anyone` link creations (last 7 to 180 days) | Admin SDK Reports API (`activities.list`, `applicationName=drive`) | Tier A (No DWD) |
| Overly broad Shared Drives (all-staff groups with Manager/Content Manager) | Drive API `drives.list` + `permissions.list` (`useDomainAdminAccess=true`) | Tier A (No DWD) |
| Admin Console Security Investigation Tool CSV ingestion | Local CSV / Google Sheet import | User MCP |
| Point-in-time My Drive permission scan across all users | Drive API `files.list` + `permissions.list` (or GAM/Export) | Tier B (Opt-in DWD) |
| Blast-radius scoring (P0 / P1 / P2) from metadata & Drive Labels only | Policy engine (`oversharing-policy.yaml`) | Local / Agent |
| Staged owner-review emails & tracking sheet | Workspace User MCP (Sheets + Gmail) | User MCP |
| Surgical removal of `domain`/`anyone` permission IDs (keeps named users) | Drive API `permissions.delete` (approval-gated) | Tier A/B (Approved) |
| Weekly scheduled drift check for newly overshared files | Antigravity cron or Gemini Enterprise Scheduled Routine | Tier A (No DWD) |

---

## 10-Minute Quickstart

1. **Install the skill:** Copy this folder into `.agent/skills/gemini-oversharing-preflight/` (Antigravity, Claude Code, Codex, Gemini CLI) or attach `SKILL.md` and `references/` in Gemini Enterprise.
2. **Create the tracking Sheet:** Import [templates/oversharing-review-sheet.csv](templates/oversharing-review-sheet.csv) into a Google Sheet named `Pre-Gemini Oversharing Review`.
3. **Configure your policy:** Copy [templates/oversharing-policy.example.yaml](templates/oversharing-policy.example.yaml) to `oversharing-policy.yaml`, add your company-wide safe drives to `exclude_shared_drives`, and keep `safety.dry_run: true`.
4. **Run the read-only preflight:**
   > "Use the `gemini-oversharing-preflight` skill to run a read-only blast-radius audit using `oversharing-policy.yaml` and populate the review Sheet."
5. **Schedule weekly monitoring:** Follow [references/auth-and-schedulers.md](references/auth-and-schedulers.md) to catch newly created broad links every Monday morning.

---

## Frequently Asked Questions (FAQ)

### Does Gemini in Google Workspace bypass Google Drive permissions?
No. Gemini only accesses files that the prompting user already has permission to view. The risk is **pre-existing internal oversharing**: files shared to `Anyone in the organization` or broad groups that users previously did not know existed.

### Does this skill read the contents of our confidential Drive files?
No. It classifies risk strictly from file metadata (file name, folder/Shared Drive path, Drive Labels, owner, sharing scope, and last modified timestamp). File contents are never downloaded or sent to an LLM.

### Can we run this without Domain-Wide Delegation (DWD)?
Yes. Tier A uses standard Admin OAuth (`admin.reports.audit.readonly` plus `useDomainAdminAccess=true` on Shared Drives) and optionally ingests a CSV export from the Google Admin Console Security Investigation Tool, requiring zero DWD.

### Will removing a domain-wide link break access for people actively collaborating on a file?
No, when using surgical remediation (`remove_domain_link`). The skill deletes only the broad `type: domain` or `type: anyone` permission ID while leaving named user and group permissions untouched, and only after explicit IT or owner approval.

### What Admin Console settings should we tighten alongside this audit?
Change the default Drive link-sharing setting from "Anyone in the organization with the link" to **Restricted**, scope Gemini access by Organizational Unit (OU) while auditing sensitive departments, and review **Drive log events** in the Security Investigation Tool regularly.

---

## Package Contents

- [SKILL.md](SKILL.md): Core agent workflows (Setup, Blast-Radius Audit, Staged Remediation, Weekly Monitor).
- [references/audit-catalog.md](references/audit-catalog.md): Reports API queries, Drive API parameters, blast-radius rubric, and `gws` / GAM7 commands.
- [references/auth-and-schedulers.md](references/auth-and-schedulers.md): Least-privilege scopes and Antigravity / Gemini Enterprise scheduler templates.
- [templates/oversharing-policy.example.yaml](templates/oversharing-policy.example.yaml): Commented policy and keyword config.
- [templates/oversharing-review-sheet.csv](templates/oversharing-review-sheet.csv): Importable Google Sheet template.

## License

MIT License. Built for Google Workspace administrators.
