# Identity & Account

## Responsibility

Identity & Access answers two questions for the whole system: *who is making this request* and *are they still allowed to*. It stores accounts, checks passwords, issues access tokens and keeps track of login sessions. Every other module trusts its answer instead of checking credentials on its own, which is why this module is described first.

## Business objects

An **Account** represents both students and administrators; the difference is its `role`. Public registration always creates a `STUDENT`. An account is `ACTIVE` or `SUSPENDED`; only administrators can change this, and only for students.

An **AuthSession** is one login on one device. It is created at login and is ended by logout, by expiry, or by suspension of the account. It is not the same thing as a StudySession in the Groups module.

An **AccountStatusChange** is the audit record of every suspension or reactivation: which student, which administrator, old and new status, reason and time.

![Account state diagram](../state-diagrams/diagrams/01_account.png)

The account lifecycle is short on purpose. Registration creates an `ACTIVE` account. Suspension moves it to `SUSPENDED`, reactivation moves it back. Asking for the status the account already has is rejected and changes nothing. There is no deleted or deactivated state in this version; a suspended account keeps its profile and memberships so that reactivation restores the student's situation completely.

## Tokens and sessions

After a successful login the client receives a signed JWT with four claims: `sub` (account ID), `role`, `sid` (the AuthSession ID) and `exp`. A token is accepted only if all of the following hold: the signature and expiry are valid, the session named by `sid` has not been revoked, and the account is `ACTIVE`.

We discussed using a plain stateless JWT, which would not need a session table. We rejected it because US-03 and US-18 both require ending access immediately: a stateless token stays valid until it expires, even after logout or suspension. Storing sessions costs one lookup per request but makes both stories possible. Other modules do this check through `IdentityService.validateSession` rather than reading the token themselves, so the rule lives in one place.

## Scenarios

### Registration (US-01)

Anna opens StudyMatch for the first time. She enters her name, her university email and a password, and the frontend sends `POST /api/v1/auth/register`. The service lower-cases the email, checks it is not used yet, hashes the password with Argon2id and stores an active student account. The response is `201` with her account data; the password hash never leaves the server.

![Registration](../sequence-diagrams/diagrams/01_registration/01_registration.svg)

If the email is already used, the answer is `409` and no second account is created. Missing fields or a password shorter than 8 characters return `422`. Because the email is stored in lower case, `Anna@pw.edu.pl` and `anna@pw.edu.pl` count as the same address, which answers the open question from the user story card.

### Login (US-02)

Anna logs in with `POST /api/v1/auth/login`. With the correct password and an active account, a new AuthSession is stored and she receives an access token valid for one hour. The frontend reads `role` and opens the student dashboard; an administrator would get the admin panel.

![Login](../sequence-diagrams/diagrams/02_login/02_login.svg)

A wrong password and an unknown email both return `401` with the same message, "Invalid email or password", so an attacker cannot learn which emails are registered. A suspended account with the correct password returns `403` and the frontend shows a suspension message instead of the generic error.

### Logout (US-03)

When Anna clicks "Log out" on her laptop, the frontend sends `POST /api/v1/auth/logout` with her token. The service revokes only the session named in `sid` and returns `204` without a body. The frontend deletes the token and opens the login page. Her phone, which has its own session, stays logged in.

![Logout](../sequence-diagrams/diagrams/04_logout/04_logout.svg)

If the token has already expired or was revoked, the answer is `401`; the frontend treats this the same as a successful logout, because the user's goal is reached either way. Only a server error keeps the session valid, so the user can try again.

### Suspension and reactivation (US-18)

An administrator decides to suspend Tom after reviewing reports about him. The Admin Panel sends `PATCH /api/v1/admin/users/{userId}/status` with `{"status":"SUSPENDED","reason":"..."}`. In one database transaction the service changes the status, revokes all of Tom's sessions and writes an AccountStatusChange record. From his next request on, every token Tom holds is rejected with `401`, and he cannot log in again. He also disappears from partner search results.

![Account suspension](../sequence-diagrams/diagrams/03_account_suspension/03_account_suspension.svg)

The transaction matters: if the status were updated but the sessions not revoked, Tom could keep working with an old token until it expires. Moderation's "Suspend Account" scenario calls this same endpoint, so suspension behaves the same whether or not it follows a report. Resolving a report does not suspend anyone automatically; it is a separate decision of the administrator.

Reactivation uses the same endpoint with `"status":"ACTIVE"`. The revoked sessions are not restored, so Tom logs in again with his old password and gets a new token.

![Account reactivation](../sequence-diagrams/diagrams/05_account_reactivation/05_account_reactivation.svg)

The request is rejected with `403` if the caller is not an administrator, if an administrator tries to change their own status, or if the target is an administrator account. It returns `404` for an unknown account, `409` when the account already has the requested status, and `422` when the reason is missing.

## Endpoints

| Method | Path | Auth | Success | Errors |
|---|---|---|---|---|
| POST | `/auth/register` | none | 201 `Account` | 409, 422, 500 |
| POST | `/auth/login` | none | 200 `LoginResponse` | 401, 403, 422, 500 |
| POST | `/auth/logout` | Bearer | 204, no body | 401, 500 |
| GET | `/users/me` | Bearer | 200 `Account` | 401, 403, 500 |
| PATCH | `/users/me` | Bearer | 200 `Account` | 401, 403, 422, 500 |
| PATCH | `/admin/users/{userId}/status` | Bearer, ADMIN | 200 `Account` | 401, 403, 404, 409, 422, 500 |

Example login response:

```json
{
  "accessToken": "eyJhbGciOiJSUzI1NiJ9...",
  "tokenType": "Bearer",
  "expiresIn": 3600
}
```

Example account:

```json
{
  "userId": "11111111-1111-4111-8111-111111111111",
  "email": "anna@pw.edu.pl",
  "displayName": "Anna",
  "role": "STUDENT",
  "accountStatus": "ACTIVE",
  "createdAt": "2026-10-01T08:00:00Z"
}
```

The email appears only in the account owner's own data and in the Admin Panel. Other students see the public profile from the Profile & Matching module, which has no email.

## Acceptance criteria

### US-01 Create an account
- A name, an unused valid email and a password of at least 8 characters create an active student account.
- An email that already has an account is rejected and no second account is created, also when it differs only in letter case.
- Missing or invalid fields are identified and no account is created.
- A request that tries to set the administrator role is rejected.

### US-02 Log in
- A student with correct credentials reaches the student dashboard; an administrator reaches the admin panel.
- A wrong password and an unknown email give the same message, "Invalid email or password".
- A suspended account is denied with a suspension message even with the correct password.

### US-03 Log out
- Logging out ends the current session and opens the login page.
- A later request with the ended session is rejected with `401`.
- Sessions on other devices stay active, and account, profile and memberships are unchanged.

### US-18 Manage student account status
- Suspension with a reason marks the account suspended, ends all its sessions and rejects further protected actions.
- A suspended student does not appear in partner search and cannot log in.
- Reactivation allows a new login with the same password; old sessions stay ended.
- Every status change is recorded with the administrator, the reason and the time.
- Suspending a suspended account, or reactivating an active one, is rejected and changes nothing.

## Open points

- Repeated failed logins are not limited in this version. A temporary lock after several failures would be the first extension.
- Inactive sessions expire with their token after one hour; there is no refresh token. If this proves inconvenient, a refresh token bound to the same AuthSession can be added without changing the other modules.
