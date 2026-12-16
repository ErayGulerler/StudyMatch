# Moderation – Sequence Diagrams

Scenarios: **Submit Report**, **Resolve Report**, **Suspend Account**.
Related user stories: US-16 (report a student), US-17 (review and resolve reports), US-18 (suspend or reactivate a student account).

Participants in every diagram: Actor (Student / Admin) → Frontend → REST Controller → Service → PostgreSQL.
API contract: [`docs/api/moderation.yaml`](../api/moderation.yaml). Suspend Account reuses the Identity endpoint from [`docs/api/identity.yaml`](../api/identity.yaml).

| # | Scenario | Endpoint | Source | Diagram |
|---|----------|----------|--------|---------|
| 01 | Submit Report | `POST /api/v1/reports` | [puml](sources/moderation_01_submit_report.puml) | [svg](diagrams/moderation_01_submit_report.svg) |
| 02 | Resolve Report | `GET /api/v1/admin/reports`, `PATCH /api/v1/admin/reports/{reportId}` | [puml](sources/moderation_02_resolve_report.puml) | [svg](diagrams/moderation_02_resolve_report.svg) |
| 03 | Suspend Account | `PATCH /api/v1/admin/users/{userId}/status` (Identity) | [puml](sources/moderation_03_suspend_account.puml) | [svg](diagrams/moderation_03_suspend_account.svg) |

## Shared rules

- Every request carries `Authorization: Bearer <access_token>`. JWT claims: `sub` (userId, UUID), `role` (`STUDENT` | `ADMIN`), `sid` (session UUID) and `exp`.
- `reporterId` and `reviewedById` are taken from `sub`, never from the request body.
- IDs are UUIDs, timestamps are ISO 8601 in UTC, statuses are uppercase enums.
- Errors use the shared format `{ "error": { "code": "...", "message": "...", "timestamp": "..." } }`.
- A revoked login session returns `401`. An authenticated caller without the required permission receives `403`.
- Student-to-student blocking is outside the scope of this version.

## 01 Submit Report (US-16)

**Standard path.** The student sends `reportedUserId` and `reason`. The service checks the token, takes the reporter from `sub`, confirms the reported student exists, stores the report as `PENDING` and returns `201 Created` with the `Report`. Reporting never changes the reported account's status.

**Abnormal paths.**
- `401` – missing, invalid, expired or revoked token.
- `403` – caller is suspended or is not a `STUDENT`.
- `404 USER_NOT_FOUND` – the reported student does not exist.
- `422 VALIDATION_ERROR` – empty reason or the student reports themself.
- `409 DUPLICATE_REPORT` – the same reporter already has a `PENDING` report on this student.
- `500` – database error; nothing is saved.

## 02 Resolve Report (US-17)

**Standard path.** The admin lists reports with `GET /api/v1/admin/reports?status=PENDING&page=0&size=20` (`200`, `ReportPage`), then sends `PATCH /api/v1/admin/reports/{reportId}` with `status: "RESOLVED"` and a written `outcome`. The service stores the outcome, `reviewedById` and `resolvedAt` and returns `200 OK` with the `Report`. Resolving a report does not suspend the account.

**Abnormal paths.**
- `401` – missing, invalid, expired or revoked token.
- `403` – caller is not an `ADMIN`.
- `404 REPORT_NOT_FOUND` – unknown `reportId`.
- `422 VALIDATION_ERROR` – empty outcome or a status other than `RESOLVED`.
- `409 STATUS_CONFLICT` – the report is already `RESOLVED`, which is a terminal state in the Report state diagram.
- `500` – database error; the update is rolled back.

## 03 Suspend Account (US-18)

An administrator can suspend a student from a report or directly from the account view. This action does not require a report. Resolving a report never changes the account status, and suspending an account never resolves a report.

**Request.** The Admin Panel sends `PATCH /api/v1/admin/users/{userId}/status` with the target UUID in the path and an `AccountStatusUpdate` body containing `status: "SUSPENDED"` and a reason of 5–500 characters. The controller obtains the administrator’s ID from the validated session. The [Identity contract](../api/identity.yaml) defines this endpoint once.

**Success.** IdentityService changes the student’s status to `SUSPENDED`, revokes all login sessions and records the administrator, student, previous and new status, reason and time in `AccountStatusChange`. These writes commit together. The server returns `200 OK` with the updated `Account`.

**After suspension.** A protected request with an old token returns `401`. A login with correct credentials returns `403` while the account is suspended. The student is excluded from matching and cannot manage groups. The profile and memberships remain intact. Reactivation through the same endpoint with status `ACTIVE` permits a fresh login. Revoked sessions stay invalid.

**Abnormal paths.** Rejected requests leave the account, sessions and report unchanged.
- `401 UNAUTHORIZED` – missing, invalid, expired or revoked token.
- `403 FORBIDDEN` – the caller lacks administrator privileges, targets their own account or targets another administrator.
- `404 USER_NOT_FOUND` – no account exists for the supplied UUID.
- `422 VALIDATION_ERROR` – malformed UUID, unsupported status or missing reason, or a reason outside 5–500 characters.
- `409 STATUS_CONFLICT` – the student is already suspended.
- `500 INTERNAL_ERROR` – the database operation failed and any uncommitted changes are rolled back.
