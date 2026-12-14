# Identity & Account – API and sequence diagrams

Scenarios: **Registration**, **Login**, **Logout**, **Account Suspension**, **Account Reactivation**.
Related user stories: US-01 (create an account), US-02 (log in), US-03 (log out), US-18 (manage student account status).

Participants in every diagram: Actor → Frontend → Controller → IdentityService → PostgreSQL.
API contract: [`docs/api/identity.yaml`](../api/identity.yaml).

| # | Scenario | Endpoint | Source |
|---|----------|----------|--------|
| 01 | Registration | `POST /api/v1/auth/register` | [puml](sources/01_registration.puml) |
| 02 | Login | `POST /api/v1/auth/login` | [puml](sources/02_login.puml) |
| 03 | Account Suspension | `PATCH /api/v1/admin/users/{userId}/status` | [puml](sources/03_account_suspension.puml) |
| 04 | Logout | `POST /api/v1/auth/logout` | [puml](sources/04_logout.puml) |
| 05 | Account Reactivation | `PATCH /api/v1/admin/users/{userId}/status` | [puml](sources/05_account_reactivation.puml) |

Rendered SVGs are in `diagrams/<name>/<name>.svg`.

## Tokens and sessions

Identity & Access is the module every other module depends on, so its token rules are the shared standard.

- Login creates one `AuthSession` row and returns a signed JWT.
- JWT claims: `sub` (account UUID), `role` (`STUDENT` | `ADMIN`), `sid` (AuthSession UUID), `exp`.
- A token is accepted only if the signature and `exp` are valid, the `AuthSession` named by `sid` is not revoked, and the account is `ACTIVE`. Other modules check this through `IdentityService.validateSession`, not by reading the JWT alone.
- Because of `sid`, a single session can be ended (logout) and all sessions of an account can be ended (suspension). A plain stateless JWT would stay valid until `exp`.
- Errors use the shared format `{ "error": { "code", "message", "timestamp" } }`.

## Endpoints

| Method | Path | Auth | Success | Errors |
|---|---|---|---|---|
| POST | `/auth/register` | none | 201 `Account` | 409, 422, 500 |
| POST | `/auth/login` | none | 200 `LoginResponse` | 401, 403, 422, 500 |
| POST | `/auth/logout` | Bearer | 204, no body | 401, 500 |
| GET | `/users/me` | Bearer | 200 `Account` | 401, 403, 500 |
| PATCH | `/users/me` | Bearer | 200 `Account` | 401, 403, 422, 500 |
| PATCH | `/admin/users/{userId}/status` | Bearer, ADMIN | 200 `Account` | 401, 403, 404, 409, 422, 500 |

## 01 Registration (US-01)

**Standard path.** The visitor sends `email`, `password` (at least 8 characters) and `displayName`. The email is normalised to lower case, the password is hashed with Argon2id and an `ACTIVE` `STUDENT` account is stored. The response is `201 Created` with the `Account`, never the password hash. A `role` field in the request is rejected as an unknown field, so nobody can register as an administrator.

**Abnormal paths.** `422` – missing or invalid fields. `409` – the email is already used. `500` – database error; no account is created.

## 02 Login (US-02)

**Standard path.** The user sends email and password. If the password matches and the account is `ACTIVE`, the service creates an `AuthSession`, signs a JWT with `sid` and returns `200` with `accessToken`, `tokenType` and `expiresIn`. The frontend opens the student dashboard or the admin panel according to `role`.

**Abnormal paths.** `422` – missing credentials. `401 INVALID_CREDENTIALS` – unknown email or wrong password; both give the same message so the response does not reveal whether an email is registered. `403 ACCOUNT_INACTIVE` – correct password but the account is `SUSPENDED`.

## 03 Account Suspension (US-18)

**Standard path.** An administrator sends `{status: SUSPENDED, reason}`. In one transaction the service sets the status to `SUSPENDED`, revokes **all** `AuthSession` rows of the student and writes an `AccountStatusChange` audit record. The student's existing tokens fail validation from the next request. Profile, availability and memberships are kept.

**Abnormal paths.** `401` – missing or invalid token. `403` – caller is not an administrator, tries to suspend themselves, or targets an administrator account. `404 USER_NOT_FOUND`. `409 STATUS_CONFLICT` – the account is already suspended. `422` – invalid ID or missing reason.

Moderation's "Suspend Account" scenario calls this same endpoint, so suspension behaves identically whether it follows a report or not.

## 04 Logout (US-03)

**Standard path.** The user sends `POST /auth/logout` with the token. The service revokes the one `AuthSession` named by `sid` and returns `204`. The frontend deletes the stored token and opens the login page. Sessions on other devices stay active; no account data changes.

**Abnormal paths.** `401` – token missing, expired or already revoked. The frontend still deletes the token and shows the login page, because the user wanted to be logged out anyway. `500` – database error; the session stays valid and the user can try again.

## 05 Account Reactivation (US-18)

**Standard path.** An administrator sends `{status: ACTIVE, reason}` for a suspended student. The status changes to `ACTIVE` and an audit record is written in one transaction. Revoked sessions are not restored, so the student logs in again with the same password.

**Abnormal paths.** Same as suspension; `409` when the account is already active.

## Changes since Checkpoint 3

- Added `POST /auth/logout` and sequence 04; US-03 had no endpoint before.
- Added the `sid` claim and `AuthSession` creation at login, so sessions can be revoked.
- Suspension now revokes all sessions of the student, as US-18 requires.
- Added the reactivation sequence (05).
- Removed the `DEACTIVATED` status: it is not in the class or state diagrams, and no story creates it.
- Password minimum length changed from 12 to 8 characters to match US-01.
