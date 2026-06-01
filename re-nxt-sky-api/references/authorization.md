# Authorization (OAuth 2.0)

The SKY API uses **OAuth 2.0 Authorization Code Flow**. A user authorizes your app once; you exchange the resulting code for an access token + refresh token, then keep refreshing. Every API call carries the access token plus your subscription key.

Live docs: https://developer.blackbaud.com/skyapi/docs/authorization (and the auth-code-flow tutorial linked there).

## Two things every API request needs

```
Authorization: Bearer {access_token}
Bb-Api-Subscription-Key: {subscription_key}
```

Add `Content-Type: application/json` on any request with a JSON body (omitting it yields `415 Unsupported Media Type`).

- The **access token** comes from the OAuth flow below and expires in **60 minutes**.
- The **subscription key** is static and identifies your application's product subscription. You get it by subscribing to a SKY API product on the developer portal; a **primary** and **secondary** key then appear on your developer Profile page. Either works. (Note the header uses `Bb-Api-Subscription-Key`; you may also pass it as a `?subscription-key=` query param, but the header is conventional.)

## Endpoints

- Authorize: `https://oauth2.sky.blackbaud.com/authorization`
- Token & refresh: `https://oauth2.sky.blackbaud.com/token`

## The flow

**1. Redirect the user to authorize** (browser):

```
GET https://oauth2.sky.blackbaud.com/authorization
  ?client_id={your_app_id}
  &response_type=code
  &redirect_uri={registered_redirect_uri}
  &state={csrf_token}
```

`redirect_uri` must **exactly** match a URI registered on your app (capitalization, trailing slash). `state` is optional but recommended (CSRF protection, echoed back). There is **no `scope`** — the SKY API doesn't use it. `http://localhost` is allowed for local dev; production requires `https`.

**2. Blackbaud redirects back** with `?code={auth_code}&state=...`. The auth code expires in **5 minutes** — exchange it immediately. A denial comes back as `?error=access_denied`.

**3. Exchange the code for tokens** (server-side only — never expose the client secret in a browser):

```
POST https://oauth2.sky.blackbaud.com/token
Authorization: Basic {base64(client_id:client_secret)}
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code={auth_code}&redirect_uri={same_redirect_uri}
```

(You may instead send `client_id` and `client_secret` in the body rather than the Basic header.)

**Token response:**

```json
{
  "access_token": "eyJ0eXAiOiJKV1...",
  "token_type": "bearer",
  "expires_in": 3600,
  "refresh_token": "eb78ffd...7cb7b",
  "environment_id": "p-abc...",
  "environment_name": "...",
  "tenant_id": "...",
  "legal_entity_id": "..."
}
```

The `tenant_*` / `legal_entity_*` / `environment_*` fields are informational — you do **not** pass them on API calls. Store `access_token` and `refresh_token`.

**4. Refresh before/when the access token expires:**

```
POST https://oauth2.sky.blackbaud.com/token
Authorization: Basic {base64(client_id:client_secret)}
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token={refresh_token}
```

This returns a **new access token AND a new refresh token** — persist the new refresh token each time (it rotates). Refresh tokens last **60 days**; if one goes unused that long, the user must re-authorize.

## Practical guidance

- A 60-minute access token + rotating refresh token means a long-running sync job should refresh proactively (e.g. when a call returns `401`, refresh once and retry). Treat a `401` as "token expired or missing or subscription key invalid."
- Store `client_secret` and refresh tokens as secrets. The refresh token is a long-lived credential.
- For browser/SPA or mobile apps that can't hold a secret, Blackbaud supports a **PKCE** public-application variant — see the portal's public-application tutorial.

## Errors specific to auth

- `401` — access token expired/missing/invalid, or subscription key invalid.
- The token endpoint returns standard OAuth2 errors as `{"error": "...", "error_description": "..."}`.
