# Groups & Sessions

## Responsibility and business objects

Students can find a study group by subject, join it and see its planned sessions. Every active group has exactly one organiser. The organiser is also a member and can schedule sessions, transfer the role or delete the group.

The REST controller, `GroupSessionController`, reads the request and maps the result to an HTTP response. `GroupSessionService` asks `IdentityService` to validate the login, checks permissions and applies changes in PostgreSQL. The student making a request comes from the login token. A student can organise one group and be an ordinary member of another.

![Group, membership and study session classes](../class-diagrams/diagrams/03_groups_sessions.png)

- A [study group](../state-diagrams/diagrams/02_study_group.png) starts as `ACTIVE`. A full group stays active and searchable. Deleting it changes its state to `DELETED`.
- A membership links one student to one group and records when they joined. The member count includes the organiser. Suspending an account revokes its login sessions but preserves group memberships.
- A [study session](../state-diagrams/diagrams/03_study_session.png) belongs to one group. It starts as `SCHEDULED` and can become `CANCELLED`. Its start time determines whether it is still upcoming.

The [API reference](../sequence-diagrams/groups.md) lists all 12 operations and their request and response types. The [OpenAPI contract](../api/groups.yaml) defines the fields and validation rules. The examples below follow Anna and Tom in a Mathematics group with two places.

## US-07 | Anna creates a group

Anna sends `POST /api/v1/groups` with a `CreateGroupRequest` containing the group name, the Mathematics subject UUID and a member limit of two. The service creates the group and Anna's membership in a single transaction. The controller returns `201 Group` and the new resource's URL in the `Location` header.

![Create a group](../sequence-diagrams/diagrams/groups_01_create_group.svg)

**Acceptance criteria:** Anna is the organiser and the first member. One place remains. A limit below two or an unknown subject returns `422`. If either insert fails before commit, neither record survives.

## US-08 | Tom finds and joins the group

Tom searches with `GET /api/v1/groups?subjectId={subjectId}` and receives `200 GroupPage`. He can check the count with `GET /api/v1/groups/{groupId}` (`200 Group`). To join, he sends `POST /api/v1/groups/{groupId}/members` without a body. The service locks the group, checks membership and capacity, and adds Tom. The controller returns `201 JoinGroupResponse` with his membership and the count of two.

![Find and join a group](../sequence-diagrams/diagrams/groups_02_join_group.svg)

**Acceptance criteria:** Tom needs no approval. Joining twice returns `409 ALREADY_MEMBER`. If two students request the last place at once, one succeeds and the other receives `409 GROUP_FULL`. The count never exceeds two.

## US-09 | A member leaves

Tom can leave with `DELETE /api/v1/groups/{groupId}/members/me`. The request has no body and removes only his membership. The controller returns `204` with no body. Anna cannot use this operation while she is the organiser.

![Leave a group](../sequence-diagrams/diagrams/groups_04_leave_group.svg)

**Acceptance criteria:** Leaving frees a place and removes the group's sessions from the student's next list. Repeating the request returns `404`. An organiser who tries to leave receives `409 ORGANISER_CANNOT_LEAVE` and remains in charge.

## US-10 | Anna hands the group over to Tom

With both students still in the group, Anna sends `PUT /api/v1/groups/{groupId}/organiser`. Her `TransferOwnershipRequest` sets `newOrganiserId` to Tom's UUID. The service verifies that Anna is still the organiser and Tom is another member with an active account. It updates `organiserId` and returns `200 Group`.

![Transfer ownership or delete the group](../sequence-diagrams/diagrams/groups_05_group_ownership.svg)

**Acceptance criteria:** Both memberships remain. Only Tom can manage sessions now. Anna may leave in a separate request. A non-organiser receives `403`. Choosing oneself, a non-member or an inactive account returns `422` and leaves the original organiser in charge.

## US-11 | The organiser deletes the group

If nobody wants to continue, the organiser can confirm deletion in the app. In the [deletion branch of the ownership diagram](../sequence-diagrams/diagrams/groups_05_group_ownership.svg), the app sends `DELETE /api/v1/groups/{groupId}` without a body. The service marks the group as deleted, removes its memberships and cancels future scheduled sessions in one transaction. The response is `204` with no body.

**Acceptance criteria:** The group disappears from search and its sessions disappear from members' lists. Requests for the deleted group or its sessions return `404`. Student accounts and past session records remain. A non-organiser receives `403`.

## US-12 | Tom schedules a session

If the group continues, Tom can plan a Friday revision session. He sends `POST /api/v1/groups/{groupId}/sessions` with a `ScheduleSessionRequest`: a title, start and end times with explicit offsets, and a room or meeting link. The controller returns `201 StudySession` with the session URL in `Location`.

![Schedule a study session](../sequence-diagrams/diagrams/groups_03_schedule_session.svg)

**Acceptance criteria:** Members see the new session as `SCHEDULED`. The start must be in the future and the end must be later than the start. Invalid times return `422`. An ordinary member receives `403`.

## US-13 | Tom changes the plan

Tom sends `PATCH /api/v1/sessions/{sessionId}` with an `EditSessionRequest` containing only the fields he wants to change. The service checks the complete session after applying the proposed changes. A valid edit returns `200 StudySession`.

![Edit or cancel a study session](../sequence-diagrams/diagrams/groups_06_manage_session.svg)

**Acceptance criteria:** Moving a 17:00 start to 19:00 while keeping an 18:00 end returns `422` and preserves both times. Changing only the room leaves the times intact. Editing a cancelled session or one that has already started returns `409`.

## US-14 | Tom cancels Friday's session

After confirming the [cancellation](../sequence-diagrams/diagrams/groups_06_manage_session.svg), Tom sends `PATCH /api/v1/sessions/{sessionId}/status` with the `CancelSessionRequest` body `{"status":"CANCELLED"}`. The controller returns `200 StudySession` with the updated status.

**Acceptance criteria:** Members still see the cancelled entry until its original start time. Cancelling again or cancelling after the start returns `409`. A non-organiser receives `403`.

## US-15 | Members check upcoming sessions

`GET /api/v1/users/me/sessions` returns `200 SessionPage` with future sessions from the student's current active groups. The service sorts them by start time, then by session ID. Members can open a session with `GET /api/v1/sessions/{sessionId}` and receive `200 StudySession`. The app displays UTC timestamps in Europe/Warsaw time.

![List sessions and open details](../sequence-diagrams/diagrams/groups_07_read_sessions.svg)

**Acceptance criteria:** A student with no upcoming sessions receives an empty page with `totalItems: 0`. After Anna leaves, the group's sessions disappear from her next list and a saved link returns `403` without session data. Current members may still open past sessions directly.

## Conclusion

Anna can leave without disrupting Friday's plan because transferring ownership and leaving are separate actions. Tom takes over first, then Anna gives up her place. The group keeps its schedule, and current members can see any later cancellation. The [acceptance checklist](../sequence-diagrams/groups-acceptance.md) covers these outcomes, concurrent requests and rejected changes.
