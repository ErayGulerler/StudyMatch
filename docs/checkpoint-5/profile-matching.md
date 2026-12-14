# Profile & Matching

## Responsibility and business objects

ProfileService manages a student’s study profile and weekly availability. MatchingService compares those records for each search. IdentityService validates the login session and supplies the student’s identity. Registration creates the account. The first complete save creates a StudyProfile with the same account UUID. A MatchResult exists only for the search that produced it.

![Profile and matching classes](../class-diagrams/diagrams/02_profile_matching.png)

## US-04 | A student updates a study profile

Anna studies at PW and wants a partner for Mathematics. Her account identifies her and controls access. Her study profile describes what she studies and how she likes to work. A profile holds a university, one or more subject UUIDs, a study level and a preferred style. A meeting mode such as ONLINE is separate from a style such as DISCUSSION.

The frontend reads Anna's profile with GET /api/v1/profiles/me. When she changes only her study style, it sends PATCH /api/v1/profiles/me with the JSON body `{"preferredStyle":"DISCUSSION"}`. The REST controller passes the request to ProfileService. The backend verifies the Bearer JWT, checks the active student account and derives the owner from the token's subject. Anna never needs to send her user ID to select her own profile.

![Updating an existing profile](../sequence-diagrams/diagrams/matching_02_patch_profile.svg)

ProfileService merges the supplied fields with the stored profile and validates the whole result before writing to PostgreSQL. A successful update returns 200 with the saved profile. Removing the last subject returns 422 and preserves the previous profile. Another active student can read Anna's public fields with GET /api/v1/profiles/{userId}. Email, credentials and private availability are excluded.

### Acceptance criteria

- A complete profile with all four required fields can be saved and displayed.
- Saved changes appear in the profile and affect the next partner search.
- An update that leaves required information missing is rejected and the previous profile is preserved.
- When Anna saves `{"studyModes":["ONLINE"]}`, she opts in. Editing only her study style preserves that choice. Sending `{"studyModes":[]}` clears it and keeps the profile complete.

### Creating the profile

Before the first save, GET /api/v1/profiles/me returns 404 and the app opens the profile form. The first complete PATCH creates the study profile and returns 201 with a Location header. Later updates return 200. An incomplete first save returns 422 and leaves the profile absent.

## US-05 | A student sets weekly availability

Anna is free on Tuesdays from 18:00 to 20:00. The frontend reads GET /api/v1/availability/me before she edits the schedule. The response includes timeZone and an items array. An empty schedule returns 200 with an empty array, so the same editor works for a first entry and later changes.

To save, the frontend sends PUT /api/v1/availability/me with the entire schedule. For Anna, the body contains timeZone set to Europe/Warsaw and one item with weekday 2, startTime "18:00" and endTime "20:00". Weekdays run from Monday (1) to Sunday (7). These local times repeat each week. A slot begins and ends on the same day.

![Replacing weekly availability](../sequence-diagrams/diagrams/matching_05_put_availability.svg)

ProfileService checks every slot before replacing the schedule in one database transaction. A successful save returns 200 with the new schedule. Sending the same request twice produces the same slots. To delete one slot, Anna sends the remaining items. To clear all slots, she sends an empty items array with the time zone.

### Acceptance criteria

- A weekday slot is saved when its end time is later than its start.
- Editing or deleting a slot changes the availability used in the next search.
- Equal or reversed times return 422 and leave the old schedule intact.

For matching, overlapping slots on the same day are combined. For example, 18:00–19:00 and 18:30–20:00 describe one period from 18:00 to 20:00.

## US-06 | A student finds a compatible partner

Anna searches with GET /api/v1/matches?subject=Mathematics&mode=ONLINE. MatchingService loads her profile and schedule, resolves the subject name to catalogue IDs and checks the candidates. An eligible partner is another active student who shares a subject and has a positive overlap in free time. A partner free from 19:00 to 21:00 overlaps Anna by one hour. A partner starting at 20:00 has no overlap.

![Finding compatible partners](../sequence-diagrams/diagrams/matching_06_get_matches.svg)

Each distinct shared subject earns one point. The same university, study level and preferred style add one point each. Two shared subjects, the same university and style, and a different level give a score of four. Meeting mode filters candidates without changing the score. The optional mode filter accepts ONLINE. Omitting it includes eligible students regardless of their meeting preference.

### Acceptance criteria

- Return only eligible active students. Exclude Anna herself and suspended accounts.
- Sort by descending score, breaking ties by ascending user UUID. Each result includes the public profile, shared subject IDs and overlapping time slots.
- Apply all selected filters together, including university, subject and mode. With `mode=ONLINE`, exclude candidates who cleared or never set their preference. Without that filter they remain eligible. An unknown subject or invalid mode returns 422.
- When nobody qualifies, return 200 with an empty items array and display "No matching study partners found."
- When Anna lacks a complete profile or availability, return 409 and prompt her to finish setup. A search creates no group or membership.

All six operations use HTTPS and JSON. Missing, expired or revoked authentication returns 401. A valid session without the required permissions returns 403. Errors share an error object with code, message and a UTC timestamp. The full request and response schemas are in [matching.yaml](../api/matching.yaml).
