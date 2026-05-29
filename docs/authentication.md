# Authentication

The Sun OTA Partner API uses **OAuth 2.0 Client Credentials** flow via Keycloak.
Partner identity, permissions, and scope are embedded in the JWT access token.
No additional API key is required.

---

## Token Endpoint

```
POST /auth/token
```

### Request

| Field          | Type   | Required | Description                      |
|----------------|--------|----------|----------------------------------|
| `clientId`     | string | Yes      | Partner client identifier        |
| `clientSecret` | string | Yes      | Partner client secret            |
| `grantType`    | string | Yes      | Must be `client_credentials`     |

=== "cURL"

    ```bash
    curl -X POST https://api-sit.sunplatform.example/api/v2/auth/token \
      -H "Content-Type: application/json" \
      -d '{
        "clientId": "ota-partner-abc",
        "clientSecret": "s3cr3t-provided-by-sgr",
        "grantType": "client_credentials"
      }'
    ```

=== "Python"

    ```python
    import requests

    resp = requests.post(
        "https://api-sit.sunplatform.example/api/v2/auth/token",
        json={
            "clientId": "ota-partner-abc",
            "clientSecret": "s3cr3t-provided-by-sgr",
            "grantType": "client_credentials",
        },
    )
    token = resp.json()["data"]["accessToken"]
    ```

=== "JavaScript"

    ```javascript
    const resp = await fetch(
      "https://api-sit.sunplatform.example/api/v2/auth/token",
      {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          clientId: "ota-partner-abc",
          clientSecret: "s3cr3t-provided-by-sgr",
          grantType: "client_credentials",
        }),
      }
    );
    const { data } = await resp.json();
    const token = data.accessToken;
    ```

### Response

```json
{
  "data": {
    "accessToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6Ii4uLiJ9...",
    "tokenType": "Bearer",
    "expiresIn": 3600,
    "scope": "ota.read ota.book"
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "a1b2c3d4-...",
    "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
    "timestamp": "2026-05-25T08:00:00Z"
  }
}
```

---

## Using the Token

Include the access token in every request as a `Bearer` token in the
`Authorization` header:

```
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

---

## Token Lifecycle

| Property     | Value                                                    |
|-------------|----------------------------------------------------------|
| TTL         | ~3600 seconds (1 hour)                                   |
| Algorithm   | RS256 (RSA + SHA-256)                                    |
| Issuer      | Keycloak realm for the target environment                |
| Refresh     | Call `POST /auth/token` again before expiry              |

!!! warning "Do not request a token per API call"
    Cache the token and refresh it proactively when `expiresIn` approaches zero.
    Requesting a new token for every API call wastes resources and may trigger
    rate limiting on the token endpoint.

### Recommended Token Refresh Strategy

```
Token received at T with expiresIn = 3600s
Refresh at T + (3600 * 0.8) = T + 2880s  (refresh at 80% of TTL)
```

If a request returns `401 TOKEN_EXPIRED`, request a new token immediately and
retry the failed request once.

---

## Token Introspection

Validate a token without making a business API call:

```
POST /auth/introspect
```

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

---

## Scopes

| Scope       | Description                                    |
|-------------|------------------------------------------------|
| `ota.read`  | Search, browse catalogue, check availability   |
| `ota.book`  | Book, hold, confirm, cancel bookings            |

Scopes are assigned during partner onboarding and embedded in the JWT.
Contact the integration team to request additional scopes.

---

## Security Best Practices

1. **Never expose credentials in client-side code.** All API calls must originate
   from your server.
2. **Store `clientSecret` in a secrets manager** (e.g., AWS Secrets Manager,
   HashiCorp Vault), not in source code or environment files.
3. **Use TLS 1.2+** for all API communication.
4. **Rotate credentials** periodically and immediately if compromised.
5. **Monitor for `401` responses** — a spike may indicate credential compromise.
