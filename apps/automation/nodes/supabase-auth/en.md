---
node_id: "supabase-auth"
title: "Supabase Auth"
description: "Authenticate users with Supabase: sign in, sign up, sign out, get a session or refresh it"
category: "data"
subcategory: "databases"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - supabase
  - auth
  - authentication
  - users
  - action
related_nodes:
  - supabase
  - supabase-call-function
---

<!-- SECTION: header -->
# Supabase Auth

> **Category:** Data | **Type:** Action Node

Sign users in and up with [Supabase Auth](https://supabase.com/docs/guides/auth), read the user behind an access token, and refresh sessions.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Auth** node uses the Supabase JavaScript client with your project's anon key to call Supabase Auth with email and password.

| `operation` | What it does | Fields used |
|-------------|--------------|-------------|
| `signIn` | Sign in with email and password, and return the user and session tokens | `email`, `password` |
| `signUp` | Create a user with email and password | `email`, `password` |
| `signOut` | Sign out the node's client | — |
| `getSession` | Return the user that owns an access token | `accessToken` |
| `refreshSession` | Get a new session from a refresh token | `refreshToken` |

### Key Features

- **Email and password auth:** sign in and sign up
- **Session tokens in the output:** `accessToken`, `refreshToken` and `expiresAt` at the top level, ready for later nodes
- **Token check:** get the user behind an access token
- **Session refresh:** trade a refresh token for a new session

### Use Cases

- Create accounts from a sign-up form or an import
- Sign in a service user, then call protected APIs with its access token
- Check who sent a request by reading the user behind its token
- Keep a long-running integration signed in with `refreshSession`

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `host` | `string` | ✅ Yes | — | Project URL, e.g. `https://abcdefghijkl.supabase.co` |
| `anonKey` | `string` | ✅ Yes | — | Anon (public) key of the project |
| `operation` | `enum` | ❌ No | `signIn` | `signIn`, `signUp`, `signOut`, `getSession` or `refreshSession` |
| `email` | `string` | For `signIn`, `signUp` | `""` | Email of the user |
| `password` | `string` | For `signIn`, `signUp` | `""` | Password of the user |
| `accessToken` | `string` | For `getSession` | `""` | Access token (JWT) of a user |
| `refreshToken` | `string` | For `refreshSession` | `""` | Refresh token from an earlier `signIn`, `signUp` or `refreshSession` |

Find the project URL and the `anon` key in the Supabase dashboard under **Project Settings → API**. Email sign-in must be enabled under **Authentication → Providers → Email**.

The node keeps no session between runs. To act as a user across runs, store the tokens it returns and pass them back through `accessToken` or `refreshToken`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the operation. Its values can be used in fields through expressions, e.g. `{{input.email}}` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Result of the operation (see below) |
| `error` | `object` | Emitted when Supabase refuses the request |

| Operation | Output |
|-----------|--------|
| `signIn`, `signUp`, `refreshSession` | `{ user, session, accessToken, refreshToken, expiresAt }` |
| `getSession` with `accessToken` | `{ user, accessToken }` |
| `getSession` without `accessToken` | `{ user: null, session: null, message: "No active session" }` |
| `signOut` | `{ success: true, message: "Successfully signed out" }` |

When email confirmation is on, `signUp` returns the new `user` with `session: null` until the user confirms the email.

### Output Example (`signIn`)

```json
{
  "user": {
    "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
    "email": "ada@example.com",
    "role": "authenticated",
    "email_confirmed_at": "2026-12-01T09:00:00Z"
  },
  "session": {
    "access_token": "eyJhbGciOi...",
    "token_type": "bearer",
    "expires_in": 3600,
    "expires_at": 1798016400,
    "refresh_token": "v1.MRjVg...",
    "user": { "id": "7c9e6679-7425-40de-944b-e07fc1f90ae7" }
  },
  "accessToken": "eyJhbGciOi...",
  "refreshToken": "v1.MRjVg...",
  "expiresAt": 1798016400
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Sign In

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "anonKey": "your-anon-key",
  "operation": "signIn",
  "email": "ada@example.com",
  "password": "your-password"
}
```

### Example: Sign Up from Form Data

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "anonKey": "your-anon-key",
  "operation": "signUp",
  "email": "{{input.email}}",
  "password": "{{input.password}}"
}
```

### Example: Get the User Behind a Token

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "anonKey": "your-anon-key",
  "operation": "getSession",
  "accessToken": "{{input.accessToken}}"
}
```

### Example: Refresh a Session

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "anonKey": "your-anon-key",
  "operation": "refreshSession",
  "refreshToken": "{{input.refreshToken}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Sign in a user with Supabase Auth
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Auth** signs in with email and password (`signIn`).
3. **Log** shows the user and the session tokens.

Set `host`, `anonKey`, `email` and `password` to a user of your project before running it.

### Common Patterns

- **Sign-up form:** Webhook → Supabase Auth (`signUp`) → Supabase (`create` a profile row)
- **Protected API call:** Supabase Auth (`signIn`) → HTTP Request (header `Authorization: Bearer {{input.accessToken}}`)
- **Token check:** Webhook → Supabase Auth (`getSession` with the caller's token) → continue only if `user` is set

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Supabase host and anonKey are required`

**Cause:** `host` or `anonKey` is empty.

**Solution:** Copy both from **Project Settings → API**.

#### `Failed to perform auth operation: Email and password are required for sign in`

**Cause:** `email` or `password` is empty for `signIn` or `signUp`.

**Solution:** Fill both fields, or map them from the input.

#### `Failed to perform auth operation: Supabase auth error: Invalid login credentials`

**Cause:** The email or password is wrong, or the user does not exist.

**Solution:** Check the credentials, or create the user with `signUp`.

#### `Supabase auth error: Email not confirmed`

**Cause:** The project requires email confirmation and the user has not confirmed yet.

**Solution:** Confirm the email, or turn off **Confirm email** in **Authentication → Providers → Email** for testing.

#### `Supabase auth error: Invalid Refresh Token` / `invalid JWT`

**Cause:** The refresh token was already used or has expired, or the access token has expired.

**Solution:** Use the latest `refreshToken` returned by the node, or sign in again.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Supabase](/docs/supabase) - Create, read, update and delete table rows
- [Supabase Call Function](/docs/supabase-call-function) - Call a Postgres function
- [Supabase Auth docs](https://supabase.com/docs/guides/auth) - Auth settings and providers

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
