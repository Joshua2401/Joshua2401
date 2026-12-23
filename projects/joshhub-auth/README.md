# JoshHub Auth

Sign-in and session management shared by every JoshHub product.

<img src="../../assets/auth-devices.png" alt="Devices and security page with signed-in devices, two-factor code entry and security events" width="100%">

<sub>Prototype screen with invented data. The real system is private.</sub>

| | |
|---|---|
| **My role** | Design and build |
| **Stack** | PHP 8, MySQL, JavaScript (ES modules), TOTP (RFC 6238) |
| **Status** | Private, used by every section of the [JoshHub Platform](../joshhub-platform/README.md) |

## What it does

- Registration with email verification, and login by email or username
- Two-factor sign-in with an authenticator app, optional for users and **required for admins**
- A list of signed-in devices, with sign-out for one or all of them
- Limits on repeated login attempts
- Password reset by email, which also ends every existing session
- User management for admins: invite, edit, change role, ban, reset

## How a session works

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as API
  B->>A: Sign in
  A-->>B: Short-lived access token + refresh token in a protected cookie
  B->>A: Request with access token
  A-->>B: 401 once it expires
  B->>A: Refresh
  A-->>B: New access token + new refresh cookie
  B->>A: Repeat the request
```

| Choice | Why |
|---|---|
| Refresh token only in an `HttpOnly` cookie | Scripts can't read it, so an injected script can't steal a long-lived login |
| Refresh token replaced on every use, stored only as a hash | A copy of the sessions table can't be used to sign in |
| `SameSite=Strict`, limited to the API path | The browser doesn't send it on requests from other sites |
| Two-factor required for admins | A leaked password alone isn't enough |
| The same reply whether or not an account exists | Password reset can't be used to find out who has an account |

## A bug worth telling

People were being signed out long before their session should have ended.

**The cause** was a race. When several requests failed together because the access token had expired, each one started its own refresh with the same cookie. The first refresh replaced the token the others were still using, and the failure path then cleared the cookie.

**The fix I designed** is a single refresh that every request waits for, coordinated across browser tabs with the Web Locks API, plus a short grace period on the server for a token that has just been replaced.

Token rotation and concurrency have to be designed together.

---

Want a walkthrough, or something like this built? Email [joshuaemmanuel240@gmail.com](mailto:joshuaemmanuel240@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/emmanuel-joshua-3034b7290).

[All projects](../../README.md#projects) | Next: [JoshHub Invoicing](../joshhub-invoicing/README.md)
