# Authentication API

OAuth 2.0 Client Credentials flow to obtain a JWT access token.

## Standards & References used on this page

| Standard                                              | Canonical doc URL                                                                                                  |
|-------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| IETF — RFC 6749 §4.4 (OAuth Client Credentials)       | [rfc-editor.org — RFC 6749 §4.4](https://www.rfc-editor.org/rfc/rfc6749#section-4.4) · [§4.4.2 token request](https://www.rfc-editor.org/rfc/rfc6749#section-4.4.2) · [§5.2 error response](https://www.rfc-editor.org/rfc/rfc6749#section-5.2) |
| IETF — RFC 6749 §3.3 (Scopes)                         | [rfc-editor.org — RFC 6749 §3.3](https://www.rfc-editor.org/rfc/rfc6749#section-3.3)                               |
| IETF — RFC 7519 (JSON Web Token)                      | [rfc-editor.org — RFC 7519](https://www.rfc-editor.org/rfc/rfc7519)                                                |
| IETF — RFC 7518 (JWA — RS256)                         | [rfc-editor.org — RFC 7518](https://www.rfc-editor.org/rfc/rfc7518)                                                |
| IETF — RFC 6750 (Bearer Token Usage)                  | [rfc-editor.org — RFC 6750](https://www.rfc-editor.org/rfc/rfc6750)                                                |
| IETF — RFC 7662 (Token Introspection)                 | [rfc-editor.org — RFC 7662](https://www.rfc-editor.org/rfc/rfc7662) · [§2 Introspection Endpoint](https://www.rfc-editor.org/rfc/rfc7662#section-2) |
| Keycloak — Client Credentials grant                   | [keycloak.org — Securing apps (Client Credentials)](https://www.keycloak.org/docs/latest/securing_apps/) · [Token endpoint](https://www.keycloak.org/docs/latest/securing_apps/) |
| Auth0 — Client Credentials Flow                       | [auth0.com — Client Credentials Flow](https://auth0.com/docs/get-started/authentication-and-authorization-flow/client-credentials-flow) |
| Okta — Client Credentials                             | [developer.okta.com — Client Credentials](https://developer.okta.com/docs/guides/implement-grant-type/clientcreds/main/) |

| Method | Path                | Standard reference                          |
|--------|---------------------|---------------------------------------------|
| `POST` | `/auth/token`       | RFC 6749 §4.4 (Token Endpoint)              |
| `POST` | `/auth/introspect`  | RFC 7662 (Token Introspection)              |

---

## POST /auth/token

Exchange `clientId` + `clientSecret` for a JWT access token.

> **Standard reference:**
> [RFC 6749 §4.4.2 — Client Credentials Grant Access Token Request](https://www.rfc-editor.org/rfc/rfc6749#section-4.4.2) — canonical token-issuance request.
> **JWT format:** [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519), signed with RS256 per [RFC 7518](https://www.rfc-editor.org/rfc/rfc7518).
> **Keycloak implementation:** [Keycloak Token Endpoint](https://www.keycloak.org/docs/latest/securing_apps/#token-endpoint) (Sun OTA uses Keycloak as IdP).
> **Naming:** `/auth/token` is RFC-canonical wording (RFC 6749 uses "token endpoint").
> **Schema basis:** RFC 6749 request body. Sun accepts JSON instead of form-encoded for partner convenience (deviation noted).

### Request

```json
{
  "clientId": "ota-partner-abc",
  "clientSecret": "s3cr3t-provided-by-sgr",
  "grantType": "client_credentials"
}
```

| Field          | Type   | Required | Standard origin                              |
|----------------|--------|----------|----------------------------------------------|
| `clientId`     | string | ✅       | RFC 6749 `client_id`                         |
| `clientSecret` | string | ✅       | RFC 6749 `client_secret`                     |
| `grantType`    | string | ✅       | RFC 6749 `grant_type` = `client_credentials` |

!!! info "Deviation note"
    RFC 6749 mandates `application/x-www-form-urlencoded`. Sun accepts JSON to
    align with the rest of the API surface. Same deviation is used by Stripe,
    PayPal, and most modern SaaS APIs.

### Response — `200 OK`

```json
{
  "data": {
    "accessToken": "eyJhbGciOiJSUzI1NiIs...",
    "tokenType": "Bearer",
    "expiresIn": 3600,
    "scope": "ota.read ota.book"
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "timestamp": "..." }
}
```

| Field         | Standard origin                                    |
|---------------|----------------------------------------------------|
| `accessToken` | RFC 6749 `access_token` (JWT per RFC 7519)         |
| `tokenType`   | RFC 6749 `token_type` = `Bearer` (RFC 6750)        |
| `expiresIn`   | RFC 6749 `expires_in` (seconds)                    |
| `scope`       | RFC 6749 `scope` (space-separated)                 |

### Errors

| HTTP | `code`                  | RFC 6749 §5.2 equivalent         |
|------|-------------------------|----------------------------------|
| 400  | `VALIDATION_ERROR`      | `invalid_request`                |
| 401  | `TOKEN_INVALID`         | `invalid_client`                 |
| 429  | `RATE_LIMITED`          | (Sun extension; not in RFC 6749) |

---

## POST /auth/introspect

Validate a token without making a business call.

> **Standard reference:**
> [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — canonical token-validation endpoint.
> **Naming:** `/auth/introspect` matches RFC 7662 §2.

### Request

```json
{ "token": "eyJhbGciOiJSUzI1NiIs..." }
```

| Field   | Type   | Standard origin     |
|---------|--------|---------------------|
| `token` | string | RFC 7662 `token`    |

### Response — `200 OK`

```json
{
  "data": {
    "active": true,
    "clientId": "ota-partner-abc",
    "scope": "ota.read ota.book",
    "expiresAt": "2026-05-25T09:00:00Z"
  }
}
```

| Field        | Standard origin                            |
|--------------|--------------------------------------------|
| `active`     | RFC 7662 `active` (false if revoked/expired) |
| `clientId`   | RFC 7662 `client_id`                       |
| `scope`      | RFC 7662 `scope`                           |
| `expiresAt`  | RFC 7662 `exp` (rendered as ISO 8601)      |

---

## Scopes

Per [RFC 6749 §3.3](https://www.rfc-editor.org/rfc/rfc6749#section-3.3):

| Scope       | Description                                 |
|-------------|---------------------------------------------|
| `ota.read`  | Search, browse, check availability          |
| `ota.book`  | Book, confirm, cancel                       |

See [Authentication guide](../authentication.md) for token-lifecycle best practices.
