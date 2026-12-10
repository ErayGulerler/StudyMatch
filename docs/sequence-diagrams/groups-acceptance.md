# Groups & sessions acceptance scenarios

Scope: US-07–US-15. Use the [OpenAPI contract](../api/groups.yaml) and [sequence explanations](groups.md). This is an implementation checklist; there is no running backend in this documentation package.

Use active students A (organiser), B and C; an active group G with capacity 2 including A; and future session T. Reset the stated preconditions for each scenario. All paths below start with `/api/v1`. Errors use `ErrorResponse`.

| Scenario / action | Expected HTTP result | State / visibility to verify |
| --- | --- | --- |
| A creates a valid group | POST `/groups`: 201 Group + Location | Exactly one organiser, A is first member; memberCount=1. |
| Search by subject, including full G | GET `/groups?subjectId={id}`: 200 GroupPage | Matching ACTIVE groups; full groups still present; deleted groups absent. |
| B joins G with no body | POST `/groups/{G}/members`: 201 JoinGroupResponse | B inserted once; count=2; no approval needed. |
| B joins G again | Same POST: 409 ALREADY_MEMBER | No duplicate; count unchanged. |
| C joins full G | Same POST: 409 GROUP_FULL | No C membership. |
| B and C race for last free place | One 201; one 409 GROUP_FULL | Never exceed capacity. |
| B leaves G | DELETE `/groups/{G}/members/me`: 204, no body | Remove B only; sessions and A remain. |
| B repeats leave | Same DELETE: 404 RESOURCE_NOT_FOUND | No other membership removed. |
| A attempts to leave as organiser | Same DELETE: 409 ORGANISER_CANNOT_LEAVE | A remains organiser and member. |
| C joins after B leaves | POST members: 201 | Freed place is reusable. |
| A transfers to member B | PUT `/groups/{G}/organiser`, newOrganiserId=B: 200 Group | Both remain members; only B is organiser. |
| A transfers to self, inactive student or non-member | Same PUT: 422 VALIDATION_ERROR | Organiser unchanged. |
| Non-organiser attempts transfer/delete/schedule/edit/cancel | Corresponding operation: 403 FORBIDDEN | No write occurs. |
| Former organiser A leaves after transfer to B | DELETE members/me: 204 | B remains organiser; group survives. |
| A schedules T with valid future start/end | POST `/groups/{G}/sessions`: 201 StudySession + Location | T is SCHEDULED; visible to current members. |
| Schedule with start in past or end <= start | Same POST: 422 VALIDATION_ERROR | No session inserted. |
| A edits only T title | PATCH `/sessions/{T}`: 200 StudySession | Title changes; other fields preserved. |
| Edit with {}, null, unknown field or invalid merged time range | Same PATCH: 422 VALIDATION_ERROR | Entire update rejected. |
| A cancels future T | PATCH `/sessions/{T}/status`, status=CANCELLED: 200 StudySession | T remains stored; cancelled future T remains visible. |
| Edit/cancel cancelled or started T | Respective PATCH: 409 SESSION_NOT_EDITABLE / SESSION_NOT_CANCELLABLE | No mutation; repeat cancel also 409. |
| B reads upcoming sessions then leaves G and reads again | GET `/users/me/sessions`: 200 SessionPage both times | After leave commits, no G sessions in B's list. |
| B reads T directly after leaving G | GET `/sessions/{T}`: 403 FORBIDDEN | Response has no session data. |
| Member reads past session details | GET `/sessions/{T}`: 200 StudySession | Past details allowed; absent from upcoming list. |
| Student with no memberships reads upcoming sessions | GET `/users/me/sessions`: 200 SessionPage | items=[], totalItems=0. |
| A deletes G after UI confirmation | DELETE `/groups/{G}`: 204, no body | DELETED, no memberships, future scheduled sessions cancelled atomically; past sessions/accounts preserved. |
| Use deleted group / its session resource | Resource operation: 404 RESOURCE_NOT_FOUND | No resurrection; excluded from search/upcoming lists. |
| Missing/invalid/expired/revoked bearer token | Any operation: 401 UNAUTHORIZED | No protected data/write. |
| Valid identity but inactive account or wrong role | Any operation: 403 FORBIDDEN | No protected data/write. |
| Malformed UUID/query/schema; join body supplied | Relevant operation: 422 VALIDATION_ERROR | No writes. |
| Malformed JSON / unsupported body content type | JSON-body operation: 400 / 415 | Error envelope; no writes. |
| Force a database failure before commit | Mutation: 500 INTERNAL_ERROR | All transaction writes roll back; no internal details exposed. |
| Leave races with transfer or delete | Serialize on group lock; recheck current state | Exactly one organiser while ACTIVE; no orphan membership after delete. |
| Join races with deletion | Join may commit first, then be removed, or deletion wins and join gets 404 | Final DELETED group has no memberships. |

A lost response or commit acknowledgement does not prove rollback. Refresh state before retrying create/schedule; these POST operations do not provide idempotency keys. A successfully committed join retry returns 409; a successfully committed leave retry returns 404.

## Completion status

- API contract: all 12 controller operations and request/response schemas defined.
- UML: creation, joining, leaving, transfer/deletion, scheduling, editing/cancellation and session reads covered.
- Exports: generated from the matching PlantUML sources.
- Backend execution: not performed; scenarios above await a runnable implementation.
