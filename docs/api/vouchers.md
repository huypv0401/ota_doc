# Vouchers API

Retrieve and download vouchers / e-tickets for `CONFIRMED` bookings.

## Standards & References used on this page

| Standard                                  | Canonical doc URL                                                                                                  |
|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| OpenTravel — Voucher / `DocDistribution`  | [opentravel.org](https://opentravel.org/) · [Hotel 2.0 active work](https://www.opentraveldevelopersnetwork.com/hotel-20-availability-and-reservation) |
| Stripe — Files API                        | [docs.stripe.com — Files](https://docs.stripe.com/api/files)                                                       |
| AWS S3 — Presigned URL                    | [docs.aws.amazon.com — Sharing an object with a presigned URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html) |
| Amadeus — Trip Documents                  | [developers.amadeus.com — Trip APIs](https://developers.amadeus.com/self-service/category/trip)                    |
| IATA — Boarding-pass / e-ticket standards | [iata.org — Passenger experience](https://www.iata.org/en/programs/passenger/)                                     |
| RFC 6238 (TOTP — QR redemption)           | [rfc-editor.org — RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) (referenced by Sun's QR-redemption flow)       |
| BCP 47 (language tag)                     | [rfc-editor.org — RFC 5646](https://www.rfc-editor.org/rfc/rfc5646)                                                |


| Method | Path                                       | Standard reference                          |
|--------|--------------------------------------------|---------------------------------------------|
| `GET`  | `/bookings/{id}/vouchers`                  | OpenTravel `OTA_VoucherRetrieveRQ`          |
| `POST` | `/bookings/{id}/vouchers/download`         | Stripe `POST /v1/files` (signed URL)        |

All endpoints require `Authorization: Bearer {jwt}`.

---

## GET /bookings/{id}/vouchers

List all vouchers attached to a `CONFIRMED` booking.

> **Standard:** [OpenTravel `OTA_VoucherRetrieveRQ`](https://opentravel.org/).
> **REST exemplar:** [Amadeus Trip Documents — Boarding Pass](https://developers.amadeus.com/self-service/category/trip).

!!! warning "Roadmap — fields planned for v2.1"
    **Response — planned:**
    `items[].title` · `issuedAt` · `validFrom` / `validTo` ·
    `redemptionMethod` · `deliveryFormat` ·
    `downloadExpiresAt` · `sizeBytes` · `mimeType` · `metadata`

### Response — `200 OK`

```json
{
  "data": {
    "bookingId": "7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-2607-000123",
    "items": [
      {
        "voucherId": "v-001-abc",
        "type": "HOTEL_VOUCHER",
        "code": "HV-2607-001",
        "title": "Novotel Da Nang — Hotel voucher",
        "issuedAt": "2026-05-29T08:05:30.000Z",
        "validFrom": "2026-07-01T14:00:00+07:00",
        "validTo":   "2026-07-03T12:00:00+07:00",
        "status": "ACTIVE",
        "redemptionMethod": "PRINT",
        "deliveryFormat": "PDF_URL",
        "downloadUrl": "https://api.sunplatform.example/api/v2/vouchers/v-001-abc/file",
        "downloadExpiresAt": "2026-05-29T08:15:30.000Z",
        "sizeBytes": 148320,
        "mimeType": "application/pdf",
        "metadata": {
          "hotelName": "Novotel Da Nang Premier Han River",
          "guestName": "Anna Nguyen",
          "checkin":  "2026-07-01",
          "checkout": "2026-07-03"
        }
      },
      {
        "voucherId": "v-002-def",
        "type": "PARK_TICKET",
        "code": "PT-BANA-2607-A1",
        "title": "Ba Na Hills — Adult ticket",
        "issuedAt": "2026-05-29T08:05:30.000Z",
        "validFrom": "2026-07-02T07:30:00+07:00",
        "validTo":   "2026-07-02T22:00:00+07:00",
        "status": "ACTIVE",
        "redemptionMethod": "DIGITAL",
        "deliveryFormat": "QRCODE",
        "downloadUrl": "https://api.sunplatform.example/api/v2/vouchers/v-002-def/file",
        "downloadExpiresAt": "2026-05-29T08:15:30.000Z",
        "sizeBytes": 12048,
        "mimeType": "image/png",
        "metadata": {
          "destination": "Ba Na Hills Sun World",
          "variantCode": "ADT",
          "qrPayload": "BANA-2026-07-02-A1"
        }
      }
    ],
    "totalCount": 2
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "fab85f64-5717-4562-b3fc-2c963f66afc1",
    "traceId":   "fb092f3577b34da6a3ce929d0e0e8888",
    "timestamp": "2026-05-29T09:00:00.000Z"
  },
  "links": {
    "self":     "/api/v2/bookings/7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55/vouchers",
    "download": "/api/v2/bookings/7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55/vouchers/download"
  }
}
```

| Field                   | Standard origin                                                |
|-------------------------|----------------------------------------------------------------|
| `items[].voucherId`     | OpenTravel `Voucher/@ID`                                       |
| `items[].type`          | OpenTravel `Voucher/@Type` ∈ `{E_TICKET, HOTEL_VOUCHER, PARK_TICKET, EXPERIENCE_VOUCHER}` |
| `items[].code`          | OpenTravel `Voucher/@Code` (human-readable)                    |
| `items[].issuedAt`      | OpenTravel `Voucher/@IssueDateTime`                            |
| `items[].validFrom` / `validTo` | OpenTravel `Voucher/EffectivePeriod`                   |
| `items[].status`        | OpenTravel `Voucher/@Status` ∈ `{ACTIVE, USED, EXPIRED, REFUNDED}` |
| `items[].redemptionMethod` | OpenTravel `DeliveryMethods` ∈ `{DIGITAL, PRINT, MANIFEST}` |
| `items[].deliveryFormat`| Sun: `PDF_URL` \| `QRCODE` \| `CODE128`                        |
| `items[].downloadUrl`   | Pre-signed download URL ([AWS S3 presigned URL convention](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html)) |
| `items[].downloadExpiresAt` | TTL ~10 min                                                 |
| `items[].metadata`      | Sun: voucher-type-specific extras (hotel/guest/QR payload/etc.) |

### Errors

| HTTP | `code`                                          |
|------|-------------------------------------------------|
| 404  | `BOOKING_NOT_FOUND`                             |
| 409  | `BOOKING_STATE_CONFLICT` (must be `CONFIRMED`)  |

---

## POST /bookings/{id}/vouchers/download

Get a single download URL bundle (PDF/ZIP) for selected vouchers.

> **Standard:** [Stripe Files API](https://docs.stripe.com/api/files) — canonical signed-URL pattern.

!!! warning "Roadmap — fields planned for v2.1"
    **Request — planned:** `format` (`ZIP` variant) · `deliveryEmail`
    **Response — planned:** `voucherCount` · `emailDispatched` · `emailDispatchedAt`

### Request body

```json
{
  "voucherIds": ["v-001-abc", "v-002-def"],
  "format": "PDF",
  "language": "vi-VN",
  "deliveryEmail": "anna.nguyen@example.com"
}
```

| Field            | Type   | Required | Standard origin                                            |
|------------------|--------|----------|------------------------------------------------------------|
| `voucherIds`     | uuid[] | optional | Omit = download all vouchers in the booking                |
| `format`         | enum   | optional | `PDF` (default) \| `ZIP`                                   |
| `language`       | string | optional | BCP 47. Default booking's language                         |
| `deliveryEmail`  | email  | optional | If provided, voucher PDF is also emailed                   |

### Response — `200 OK`

```json
{
  "data": {
    "downloadUrl": "https://api.sunplatform.example/api/v2/downloads/dn-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
    "expiresAt": "2026-05-29T09:10:00.000Z",
    "ttlSeconds": 600,
    "format": "PDF",
    "sizeBytes": 248320,
    "mimeType": "application/pdf",
    "voucherCount": 2,
    "emailDispatched": true,
    "emailDispatchedAt": "2026-05-29T09:00:01.000Z"
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "2026-05-29T09:00:00.000Z" }
}
```

| Field                | Standard origin                                            |
|----------------------|------------------------------------------------------------|
| `downloadUrl`        | Single-use pre-signed URL                                  |
| `expiresAt` / `ttlSeconds` | ~10 min TTL                                          |
| `emailDispatched`    | `true` if `deliveryEmail` was provided and accepted        |
| `emailDispatchedAt`  | Timestamp the email was queued                             |

### Errors

| HTTP | `code`                                          |
|------|-------------------------------------------------|
| 400  | `VOUCHER_NOT_AVAILABLE` (still being generated) |
| 404  | `VOUCHER_NOT_FOUND`                             |
| 409  | `BOOKING_STATE_CONFLICT`                        |

---

## Voucher status lifecycle

Per [OpenTravel `Voucher/@Status`](https://opentravel.org/) enum:

```
ACTIVE  ──(guest redeems)──→ USED
ACTIVE  ──(TTL elapsed)────→ EXPIRED
ACTIVE  ──(booking cancelled)→ REFUNDED
```

Once a voucher is `USED`, `EXPIRED`, or `REFUNDED`, it cannot be re-downloaded.
