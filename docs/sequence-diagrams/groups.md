# Group & Session API and sequence diagrams

Checkpoint 3 contribution for **US-07–US-15**, following the existing Group & Session class design. This folder contains a proposed REST contract and UML sequences, not a runnable backend implementation.

## Files

- [`groups.yaml`](../api/groups.yaml): standalone OpenAPI 3.0.3 contract, including all endpoint parameters, request bodies, response schemas and status codes.
- [`sources/`](sources/): editable PlantUML sequence diagrams.
- [`diagrams/`](diagrams/): SVG exports rendered from those exact sources.

| Scenario | REST request | Source | Export |
| --- | --- | --- | --- |
| Create group, US-07 / UC-14 | `POST /api/v1/groups` | [PlantUML](sources/groups_01_create_group.puml) | [SVG](diagrams/groups_01_create_group.svg) |
| Join group, US-08 / UC-16 | `POST /api/v1/groups/{groupId}/members` | [PlantUML](sources/groups_02_join_group.puml) | [SVG](diagrams/groups_02_join_group.svg) |
| Schedule session, US-12 / UC-21 | `POST /api/v1/groups/{groupId}/sessions` | [PlantUML](sources/groups_03_schedule_session.puml) | [SVG](diagrams/groups_03_schedule_session.svg) |

## Shared conventions

- Base path: **`/api/v1`**. The OpenAPI server `https://api.studymatch.example/api/v1` is illustrative, not deployed.
- Every operation requires `Authorization: Bearer <access_token>`. JWT claims follow the Identity module: `sub` is a UUID, `role` is `STUDENT` or `ADMIN`, and `exp` sets expiry. Validate revocation and account activity through `IdentityService.validateSession`, not just the JWT signature.
- All operations here require an active **STUDENT**. Organiser is a role within a group, not another JWT role. ADMIN does not automatically bypass student, membership or organiser checks.
- Caller identity comes from the validated token. Request bodies cannot set `studentId`, `organiserId`, member counts or entity status, except the dedicated session-cancellation request.
- IDs are UUIDs. Input times require ISO 8601 offsets. Responses use UTC; the frontend displays **Europe/Warsaw**.
- JSON-body requests use `Content-Type: application/json`. Request schemas reject unknown fields. Required names/titles/locations must contain non-whitespace text.
- Every error has the same shape as the existing Identity and Moderation contracts:

```json
{
  "error": {
    "code": "GROUP_FULL",
    "message": "The group has no available places.",
    "timestamp": "2026-12-10T18:00:00Z"
  }
}
```

## REST Controller and exact endpoints

**GroupSessionController** is the HTTP boundary shown explicitly in every sequence. It reads the bearer token and path/query/body, calls the corresponding **GroupSessionService** operation, and maps the result or domain failure to the responses below. The service validates identity with **IdentityService**, enforces permissions and business rules, and coordinates PostgreSQL transactions. Database records and internal exceptions are not returned directly.

The `operationId` values in `groups.yaml` are the proposed controller method names. They map to the same service operations. `getGroup` and `getSession` are read handlers supporting resource links and details; they are not new user stories.

All endpoints below include `/api/v1`. Every operation can return **401, 403, 422 or 500**. JSON-body operations also document **400** for malformed JSON and **415** for an unsupported media type. Resource/state errors are listed per row.

| Controller / service operation | Method and full path | Request | Success | Additional errors |
| --- | --- | --- | --- | --- |
| `createGroup` | `POST /api/v1/groups` | `CreateGroupRequest` | **201** `Group`, `Location: /api/v1/groups/{groupId}` | — |
| `searchGroups` | `GET /api/v1/groups` | Optional `subjectId`, `page=0`, `size=20` | **200** `GroupPage` | — |
| `getGroup` | `GET /api/v1/groups/{groupId}` | UUID path | **200** `Group` | 404 |
| `joinGroup` | `POST /api/v1/groups/{groupId}/members` | UUID path, **no body** | **201** `JoinGroupResponse` | 404, 409 |
| `leaveGroup` | `DELETE /api/v1/groups/{groupId}/members/me` | UUID path, no body | **204**, **no body** | 404, 409 |
| `transferOwnership` | `PUT /api/v1/groups/{groupId}/organiser` | `TransferOwnershipRequest` | **200** `Group` | 404 |
| `deleteGroup` | `DELETE /api/v1/groups/{groupId}` | UUID path, no body | **204**, **no body** | 404 |
| `scheduleSession` | `POST /api/v1/groups/{groupId}/sessions` | `ScheduleSessionRequest` | **201** `StudySession`, `Location: /api/v1/sessions/{sessionId}` | 404 |
| `getSession` | `GET /api/v1/sessions/{sessionId}` | UUID path | **200** `StudySession` | 404 |
| `editSession` | `PATCH /api/v1/sessions/{sessionId}` | `EditSessionRequest` | **200** `StudySession` | 404, 409 |
| `cancelSession` | `PATCH /api/v1/sessions/{sessionId}/status` | `CancelSessionRequest` | **200** `StudySession` | 404, 409 |
| `upcomingSessions` | `GET /api/v1/users/me/sessions` | Optional `page=0`, `size=20` | **200** `SessionPage` | — |

### Schema summary

Full required/optional fields, enums, formats, limits and examples are in [`groups.yaml`](../api/groups.yaml).

| Schema | Fields / rules |
| --- | --- |
| `CreateGroupRequest` | Required `name`, `subjectId`, integer `memberLimit >= 2`; optional `description`. Creator identity is never supplied. |
| `TransferOwnershipRequest` | Required `newOrganiserId` UUID. Target must be another active member. |
| `ScheduleSessionRequest` | Required `title`, `startsAt`, `endsAt`, `locationOrLink`. Start must be future and end later. |
| `EditSessionRequest` | One or more of the four scheduling fields; validate the merged session. Empty objects, nulls and unknown fields are invalid. |
| `CancelSessionRequest` | Required `status`, whose only allowed value is `CANCELLED`. |
| `Group` | `groupId`, `name`, `subjectId`, nullable `description`, `organiserId`, `memberCount`, `memberLimit`, `status: ACTIVE`. Count includes the organiser. |
| `Membership` | `groupId`, `studentId`, `joinedAt`. |
| `JoinGroupResponse` | `membership`, updated `memberCount`, `memberLimit`. Counts describe the successful transaction snapshot. |
| `StudySession` | `sessionId`, `groupId`, `title`, `startsAt`, `endsAt`, `locationOrLink`, `status` (`SCHEDULED` or `CANCELLED`). |
| `GroupPage` / `SessionPage` | `items`, `page`, `size`, `totalItems`. Zero-based pages, size 1–100. |
| `ErrorResponse` | `error.code`, `error.message`, `error.timestamp`. |

### Status-code rules

- **400 BAD_REQUEST**: malformed JSON on a JSON-body operation.
- **401 UNAUTHORIZED**: token missing, invalid, expired or revoked. Return this before exposing protected resource data.
- **403 FORBIDDEN**: validated identity is inactive, wrong role, not the current organiser or not a current member where required. A suspended account whose session was already revoked gets 401, consistent with Identity.
- **404 RESOURCE_NOT_FOUND**: group does not exist or is deleted, session does not exist or belongs to a deleted group, or the membership being removed does not exist.
- **409 ALREADY_MEMBER / GROUP_FULL**: joining would duplicate membership or exceed capacity.
- **409 ORGANISER_CANNOT_LEAVE**: organiser must transfer ownership or delete the group first.
- **409 SESSION_NOT_EDITABLE / SESSION_NOT_CANCELLABLE**: existing session is cancelled or its start is no longer in the future.
- **415 UNSUPPORTED_MEDIA_TYPE**: body operation does not use JSON.
- **422 VALIDATION_ERROR**: invalid schema, UUID, query value, required field, time range, unknown subject, invalid new organiser or unexpected join body.
- **500 INTERNAL_ERROR**: unexpected internal failure. Uncommitted changes roll back; error bodies expose no internal details.

Syntactic input failures can be detected before resource lookup. Business authorisation occurs after identity validation and, for ownership, after loading the resource. Do not return session contents to a non-member.

## Short flow explanations

### 01 Create group

A student submits `CreateGroupRequest`. The REST Controller calls `createGroup(token, data)`. The service validates the account, role and fields, then creates the ACTIVE group and organiser's membership **in one transaction**. After commit, the controller returns **201 + Group** and its resource location. Invalid input returns **422**, access failures **401/403**, and a database failure before commit rolls back both inserts and returns **500**. Group names need not be unique.

### 02 Join group

After a **200 GroupPage** search result, the student submits an empty-body membership POST. The service derives the student ID from the token, locks the group row and checks that the group is ACTIVE, the student is not a member, and capacity remains. It inserts the membership and commits before returning **201 + JoinGroupResponse**. A missing/deleted group gets **404**, existing membership **409 ALREADY_MEMBER**, and no free place **409 GROUP_FULL**. All membership mutations lock the same group row, and `UNIQUE(groupId, studentId)` prevents duplicates. Two concurrent requests for the last place cannot both succeed. No organiser approval is needed.

### 03 Schedule session

The organiser submits `ScheduleSessionRequest`. The service validates identity, locks the group, verifies current ownership and checks the required fields and times. It creates a SCHEDULED session and returns **201 + StudySession** with its location. A regular member gets **403**, a missing/deleted group **404**, and invalid fields or times **422**. Current members see the new session when they next call **GET /api/v1/users/me/sessions**, receiving **200 + SessionPage**. Availability does not restrict scheduling; no reminders or meeting-link generation are added.

The diagrams explicitly show 401/403/404/409/422/500 paths where relevant. Common HTTP parsing/media-type failures are described in controller notes rather than repeated as large fragments.

## Other operations and consistency

- **Leave:** only the acting non-organiser membership is removed; its sessions disappear from that student's list.
- **Transfer:** current organiser assigns another active member while both retain membership. `IdentityService.lookUpAccount` is needed to check the target account's current activity, in addition to the existing session-validation dependency.
- **Delete:** frontend requests confirmation. Under the group lock, mark DELETED, remove memberships and cancel future SCHEDULED sessions in one transaction. Preserve accounts and past sessions.
- **Edit/cancel:** lock the group before the session, verify current ownership and state, then update atomically. Cancellation is terminal.
- **Read sessions:** only current members of ACTIVE groups can see session details. Upcoming cancelled sessions stay visible with their status; sessions in deleted groups do not.
- Lock ordering is **group, then session/membership** for all related writes to avoid capacity/ownership/deletion races. Database transactions cover every multi-record change.
- A successful join retry returns 409 ALREADY_MEMBER. Create-group and schedule-session POSTs have no idempotency key in this scope. Do not blindly retry them after a timeout or unknown commit outcome: the first request may have committed even if the response was lost. The failure branches show known pre-commit failures; an uncertain commit is not evidence that no record exists.

## Contract decisions on open questions

The current [reverse-side stories](../user-stories-reverse-side.md) leave a few choices open. These are explicit proposals for this contract, rather than claims of existing implementation:

- Full groups remain searchable, with `memberCount == memberLimit`.
- No extra maximum member limit is introduced.
- Ownership transfer is immediate without target acceptance.
- Upcoming means **startsAt > now**. In-progress sessions are excluded and cannot be edited or cancelled. A known past session can still be read directly by a current member.
- No additional conflict rule prohibits overlapping sessions.
- Pagination uses `page`, `size`, `totalItems`, following the Moderation contract. Group results sort by groupId, session results by startsAt then sessionId.
- Group responses identify the organiser by UUID. Optional profile enrichment through UC-13 is not a prerequisite to create/join a group.

## Traceability and boundaries

| User story | Use cases | Controller operation(s) |
| --- | --- | --- |
| US-07 | UC-14 | createGroup, getGroup |
| US-08 | UC-15, UC-16 | searchGroups, getGroup, joinGroup |
| US-09 | UC-17 | leaveGroup |
| US-10 | UC-19 | transferOwnership |
| US-11 | UC-20 | deleteGroup |
| US-12 | UC-21 | scheduleSession |
| US-13 | UC-22 | editSession |
| US-14 | UC-23 | cancelSession |
| US-15 | UC-18 | upcomingSessions, getSession |

Sources: [user stories](../user-stories.md), [reverse-side criteria](../user-stories-reverse-side.md), [class design](../class-diagrams/README.md), [Identity contract](../api/identity.yaml), [Moderation contract](../api/moderation.yaml), and [existing sequence conventions](moderation.md), inspected at commit `fb0a2f314e328a02e447ac32d4ae6eaf15094fc4`.

Place the `docs/` folder at the repository root, merging it with the existing `docs/` folder. The API is self-contained and does not replace teammates' contracts. It adds no messaging, video calls, file sharing, reminders or room booking.

## Validate and re-export

From the repository root, with PlantUML and Python dependencies installed:

```sh
python -m pip install PyYAML openapi-spec-validator
python -m openapi_spec_validator docs/api/groups.yaml
java -jar /path/to/plantuml.jar -tsvg -o ../diagrams docs/sequence-diagrams/sources/groups_*.puml
```

SVG exports were generated with PlantUML **1.2025.10**. Keep the sources and regenerated exports together when editing a flow.
