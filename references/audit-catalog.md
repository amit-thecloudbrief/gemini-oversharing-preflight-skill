# Pre-Gemini Oversharing Audit Catalog

Exact Google API queries, blast-radius scoring rules, and safe remediation patterns.

---

## 1. Tier A Discovery Queries (Admin OAuth, No DWD)

### Drive Audit Logs (Admin SDK Reports API)
Pull recent broad-sharing events across the entire domain without touching individual user mailboxes or My Drives:
- **Endpoint:** `GET /admin/reports/v1/activity/users/all/applications/drive`
- **Scope:** `https://www.googleapis.com/auth/admin.reports.audit.readonly`
- **Key event names to filter:**
  - `change_document_visibility` (look for `visibility: people_within_domain_with_link`, `people_within_domain_can_find`, `public_on_the_web`, `people_with_link`)
  - `change_document_access_scope`
  - `change_user_access` (external domains or all-company groups added)

Example `gws` call:
```bash
gws admin reports activities list --params '{"userKey":"all","applicationName":"drive","eventName":"change_document_visibility","startTime":"2026-12-01T00:00:00Z"}'
```

### Shared Drives Permission Audit (Drive API with Domain Admin Access)
Workspace admins can list all Shared Drives and inspect their top-level permissions without DWD:
- **List Shared Drives:** `GET /drive/v3/drives?useDomainAdminAccess=true`
- **List permissions on a Shared Drive:** `GET /drive/v3/files/{driveId}/permissions?supportsAllDrives=true&useDomainAdminAccess=true&fields=permissions(id,type,role,emailAddress,domain)`
- **Flag when:**
  - `type == "domain"` or `type == "anyone"`, OR
  - An all-staff group (configured in `all_staff_groups`) holds `organizer`, `fileOrganizer`, or `writer` on a sensitive Shared Drive.

---

## 2. Blast-Radius Scoring Rubric (Metadata Only)

| Priority | Trigger Condition | Recommended Action |
| :--- | :--- | :--- |
| **P0 (Critical)** | Sensitivity keyword in title/path OR `Confidential`/`Restricted` Drive Label **AND** (`type: anyone` OR `type: domain` OR external personal email `@gmail.com`) | Hold Gemini rollout for affected OUs until IT approves link removal (`remove_domain_link`). |
| **P1 (High)** | Active file (modified <= 180 days) outside excluded Shared Drives with `type: domain` or `type: anyone`, OR all-staff group on non-public Shared Drive | Send owner-review email with 7-day grace period; tighten if unconfirmed. |
| **P2 (Medium)** | Stale file (untouched > 180 days) with `type: domain` link | Batch owner review or scheduled hygiene cleanup. |

---

## 3. Surgical Remediation (Approval-Gated Only)

Never delete files and never strip named collaborators. Remove **only** the broad permission ID (`type == "domain"` or `type == "anyone"`):
- **Endpoint:** `DELETE /drive/v3/files/{fileId}/permissions/{permissionId}?supportsAllDrives=true`
- **Shared Drive admin flag:** append `&useDomainAdminAccess=true` when acting on a Shared Drive as a Drive Admin.
- **Pre-check:** Always verify `permission.type in ("domain", "anyone")` right before calling `permissions.delete`.
