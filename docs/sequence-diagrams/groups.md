# Groups & Sessions: REST API and sequence diagrams

This design covers **US-07 to US-15**. The [OpenAPI contract](../api/groups.yaml) defines the HTTP interface. See the [Checkpoint 5 chapter](../checkpoint-5/groups-sessions.md) for student scenarios and the [acceptance checklist](groups-acceptance.md) for expected results.

## Diagram index

| Scenario | User stories | Source | Diagram |
| --- | --- | --- | --- |
| 01 Create a group | US-07 | [PlantUML](sources/groups_01_create_group.puml) | [SVG](diagrams/groups_01_create_group.svg) |
| 02 Find and join a group | US-08 | [PlantUML](sources/groups_02_join_group.puml) | [SVG](diagrams/groups_02_join_group.svg) |
| 03 Schedule a session | US-12 | [PlantUML](sources/groups_03_schedule_session.puml) | [SVG](diagrams/groups_03_schedule_session.svg) |
| 04 Leave a group | US-09 | [PlantUML](sources/groups_04_leave_group.puml) | [SVG](diagrams/groups_04_leave_group.svg) |
| 05 Transfer ownership or delete a group | US-10, US-11 | [PlantUML](sources/groups_05_group_ownership.puml) | [SVG](diagrams/groups_05_group_ownership.svg) |
| 06 Edit or cancel a session | US-13, US-14 | [PlantUML](sources/groups_06_manage_session.puml) | [SVG](diagrams/groups_06_manage_session.svg) |
| 07 List sessions and read details | US-15 | [PlantUML](sources/groups_07_read_sessions.puml) | [SVG](diagrams/groups_07_read_sessions.svg) |

## Shared conventions

- Base path: **`/api/v1`**. The OpenAPI server `https://api.studymatch.example/api/v1` is illustrative, not deployed.
- Every operation requires `Authorization: Bearer <access_token>`. The [Identity module](../checkpoint-5/identity.md) validates the account ID (`sub`), role (`role`), login session (`sid`) and expiry (`exp`). `IdentityService.validateSession` checks revocation and account activity. Suspension revokes login sessions but preserves group memberships.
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

### 04 Leave group

A current non-organiser member calls `DELETE /api/v1/groups/{groupId}/members/me` without a body. Under the group lock, the service checks the group and caller membership, removes only that membership and commits. The controller returns **204 with no body**. Missing/deleted groups or absent membership return **404**; the organiser receives **409 ORGANISER_CANNOT_LEAVE** and must first transfer ownership or delete the group. A subsequent upcoming-sessions query excludes the left group. The group's sessions and other memberships stay intact. Another student can take the free place.

### 05 Transfer ownership / delete group

Both operations require the current organiser and the shared group lock. The service checks that the proposed organiser is a different member and verifies account activity through `IdentityService.lookUpAccount`. On success, it changes `organiserId` and returns **200 Group**, preserving both memberships. An invalid target returns **422**. After the organiser confirms deletion, one transaction marks the group DELETED, removes memberships and cancels future SCHEDULED sessions; it returns **204 without a body**. Non-organisers get **403** and missing/deleted groups **404**. A transfer and a later leave are separate transactions; the former organiser can leave after the transfer commits.

### 06 Edit / cancel session

The service resolves the group, locks group before session and rechecks the resource, ownership and current state. Only the current organiser can change a future SCHEDULED session. Editing merges the supplied fields before validating the complete time range. After confirmation, cancellation sets the status to CANCELLED. Both return **200 StudySession**. Non-organisers get **403**, absent/deleted resources **404**, cancelled/started sessions **409**, and invalid edit data **422**. Current members still see a cancelled session in their list until its start time.

### 07 Upcoming sessions / session details

The service uses the caller's current memberships and ACTIVE groups to read sessions. Upcoming results include future cancelled sessions, sort by start time and ID and return **200 SessionPage**, including an empty page when appropriate. Direct details return **200 StudySession** to a current member, **403** to a non-member, or **404** for a missing session/deleted group. Page items and totals come from a consistent read snapshot. Reads already in progress when a membership changes may reflect their earlier snapshot; subsequent reads reflect the committed membership.

## Concurrent updates and retries

Writers lock the group before a membership or session and recheck permissions under the lock. A transfer changes the organiser, but it does not remove a membership. If a leave request arrives first, the organiser receives **409** and can try again after the transfer.

After a lost response, refresh the resource before retrying. A repeated successful join returns **409 ALREADY_MEMBER** and a repeated leave returns **404**. Create and schedule requests have no idempotency key. A timeout does not prove that the transaction failed.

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

See the [user stories](../user-stories.md), [acceptance criteria](../user-stories-reverse-side.md), [class design](../class-diagrams/README.md) and [Identity contract](../api/identity.yaml).

## Validate and re-export

From the repository root, with PlantUML and Python dependencies installed:

```sh
python -m pip install PyYAML openapi-spec-validator
python -m openapi_spec_validator docs/api/groups.yaml
java -jar /path/to/plantuml.jar -tsvg -o ../diagrams docs/sequence-diagrams/sources/groups_*.puml
```

SVG exports were generated with PlantUML **1.2025.10**. Keep the sources and regenerated exports together when editing a flow.
