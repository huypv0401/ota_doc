# Sun OTA Partner API

**API Version 2.0** | [Interactive API Reference (Swagger UI)](/api-reference)

---

## Overview

The Sun OTA Partner API is a RESTful JSON API that enables Online Travel Agency (OTA)
partners to search, book, and manage travel products on the Sun platform.

**Supported product types:**

| Product Type   | Description                                         |
|----------------|-----------------------------------------------------|
| Hotels         | Room search, rate plans, cancellation policies      |
| Flights        | Domestic & international flight search and booking  |
| Tickets        | Sun World attractions & theme park tickets          |
| Combos         | Flight + Hotel + optional Ticket packages           |
| Product Posts  | Vouchers, experiences, and lifestyle products       |

---

## Environments

| Environment | Base URL                                       | Purpose                     |
|-------------|------------------------------------------------|-----------------------------|
| Production  | `https://api.sunplatform.example/api/v2`       | Live traffic                |
| SIT         | `https://api-sit.sunplatform.example/api/v2`   | Integration testing         |
| Local       | `http://localhost:5000/api/v2`                 | Local development           |

!!! warning "Environment usage"
    Always develop and test against **SIT** before moving to Production.
    Production credentials are issued only after successful SIT certification.

!!! danger "Transport security"
    All API traffic **must** use **HTTPS with TLS 1.2+**. Plain HTTP is rejected.
    Send `Accept-Encoding: gzip` on all requests for optimal performance.

---

## Quick Start

### 1. Obtain Credentials

Contact the Sun Platform integration team to receive your `clientId` and `clientSecret`.
See [Getting Started](getting-started.md) for the full onboarding checklist.

### 2. Authenticate

=== "cURL"

    ```bash
    curl -X POST https://api-sit.sunplatform.example/api/v2/auth/token \
      -H "Content-Type: application/json" \
      -d '{
        "clientId": "your-client-id",
        "clientSecret": "your-client-secret",
        "grantType": "client_credentials"
      }'
    ```

=== "Response"

    ```json
    {
      "data": {
        "accessToken": "eyJhbGciOiJSUzI1NiIs...",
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

### 3. Make Your First Request

Include the token in all subsequent requests:

```bash
curl -X POST https://api-sit.sunplatform.example/api/v2/hotels/availability \
  -H "Authorization: Bearer {accessToken}" \
  -H "Content-Type: application/json" \
  -d '{
    "checkin": "2026-07-01",
    "checkout": "2026-07-03",
    "adults": 2,
    "rooms": 1
  }'
```

---

## Integration Flow

The API is organized around **six functional areas** that follow a natural booking
lifecycle. All product types share the same flow:

```mermaid
graph LR
    A[Products] --> B[Availability]
    B --> C[Pricing]
    C --> D[Bookings]
    D --> E[Orders]
    E --> F[Vouchers]
```

See [Integration Flow](integration-flow.md) for detailed sequence diagrams
and per-product endpoint tables.

---

## What's Next

| Guide                                            | Description                                          |
|--------------------------------------------------|------------------------------------------------------|
| [Getting Started](getting-started.md)            | Onboarding checklist and first integration steps     |
| [Authentication](authentication.md)              | OAuth 2.0 flow, token lifecycle, and scopes          |
| [Integration Flow](integration-flow.md)          | Booking lifecycle and endpoint reference by product  |
| [Error Handling](error-handling.md)              | Error codes, retry strategies, and best practices    |
| [Webhooks](webhooks.md)                          | Real-time event notifications and signature verification |
| [Idempotency](idempotency.md)                   | Duplicate request prevention                         |
| [Pagination & Filtering](pagination-filtering.md)| Paginated responses, sorting, and filtering          |
| [Rate Limiting](rate-limiting.md)                | Rate limit headers and backoff strategies            |
| [Testing Guide](testing.md)                      | SIT environment setup and test scenarios             |
| [References & Standards](references.md)          | Industry standards we follow, with source citations  |
| [Changelog](changelog.md)                        | API version history and migration notes              |
| [Support](support.md)                            | Contact, SLA, and escalation                         |
