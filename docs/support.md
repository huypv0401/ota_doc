# Support

---

## Contact

| Channel              | Details                                                           |
|---------------------|-------------------------------------------------------------------|
| Email               | [ota-integration@sunplatform.example](mailto:ota-integration@sunplatform.example) |
| Integration support | Available Monday–Friday, 09:00–18:00 (ICT, UTC+7)                |
| Emergency hotline   | Contact your designated integration manager                       |

---

## When Reporting Issues

Include the following in every support request:

| Field              | Where to Find                                        |
|-------------------|------------------------------------------------------|
| `requestId`       | Response header `X-Request-Id` or `meta.requestId`  |
| `traceId`         | Response header `X-Trace-Id` or `meta.traceId`      |
| Environment       | SIT or Production                                    |
| Endpoint          | Full path (e.g., `POST /api/v2/hotels/book`)        |
| Timestamp         | When the issue occurred (ISO 8601 with timezone)     |
| Request body      | Redacted copy of the request (remove credentials)    |
| Response body     | Full error response                                  |

!!! tip "Always include `traceId`"
    The `traceId` allows the support team to trace your request across all
    internal services. Without it, debugging takes significantly longer.

---

## Incident Severity

| Severity | Description                                     | Response Time |
|----------|-------------------------------------------------|---------------|
| P1       | Production down, all API calls failing           | 1 hour        |
| P2       | Major feature broken (e.g., booking flow fails)  | 4 hours       |
| P3       | Minor issue, workaround available                | 1 business day|
| P4       | Documentation or cosmetic issue                  | Best effort   |

---

## Status Page

Check the API status and upcoming maintenance windows:

- **Health endpoint:** `GET /health` (no authentication required)
- **Status page:** Contact the integration team for the URL to the
  system status dashboard

---

## FAQ

### How do I get SIT credentials?

Contact [ota-integration@sunplatform.example](mailto:ota-integration@sunplatform.example)
with your company name, designated technical contact, and expected integration timeline.

### How long does SIT certification take?

Typically 2–4 weeks, depending on the number of product types you integrate.
The integration team provides a certification checklist and test scenarios.

### Can I test webhooks in SIT?

Yes. Register a callback URL (you can use tools like ngrok for local development)
and the SIT environment will deliver real webhook events for your test bookings.

### What happens when the API version changes?

See the [Changelog](changelog.md) for the versioning and deprecation policy.
Breaking changes are announced at least 90 days in advance. Non-breaking
additions (new fields, endpoints, enum values) may be added at any time.

### How do I report a security vulnerability?

Email [ota-integration@sunplatform.example](mailto:ota-integration@sunplatform.example)
with the subject line "SECURITY" and include a detailed description.
Do not disclose vulnerabilities publicly.

### A partner is challenging an API design choice. Where can I show them the standard?

See [References & Standards](references.md). Every design decision in this API
is traced to a public source the partner can independently verify. The standard
is built on **domain-appropriate public standards** — no single competitor is
mirrored. Primary references: OpenAPI 3.0.3, OpenTravel Alliance 2.0,
HTNG (hotels), IATA NDC (flights), IETF RFCs (auth, errors, idempotency,
concurrency, HMAC), W3C Trace Context, ISO 4217, BCP 47.
