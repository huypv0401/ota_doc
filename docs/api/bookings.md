# Bookings API

Query and manage bookings across all product types.

## Standards & References used on this page

| Standard                                  | Canonical doc URL                                                                                                  |
|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| OpenTravel — `OTA_ReadRQ`                 | [opentravel.org](https://opentravel.org/) · [2014A Message Users Guide (PDF)](https://www.opentraveldevelopersnetwork.com/sites/default/files/OpenTravel_2014A_Message_Users_Guide.pdf) |
| OpenTravel — `OTA_ResRetrieveRQ`          | [SynXis Developer Portal — Reservation Pull Retrieve (OTA)](https://developer.synxis.com/pms/ota/reservation_pull_retrieve) |
| OpenTravel — `OTA_CancelRQ` (preview)     | [opentravel.org](https://opentravel.org/)                                                                          |
| Stripe — Charges                          | [docs.stripe.com — Charges](https://docs.stripe.com/api/charges/list) · [Retrieve charge](https://docs.stripe.com/api/charges/retrieve) |
| Stripe — Payment Intents                  | [docs.stripe.com — Payment Intents](https://docs.stripe.com/api/payment_intents)                                   |
| Stripe — Idempotent requests              | [docs.stripe.com — Idempotent requests](https://docs.stripe.com/api/idempotent_requests)                           |
| Agoda Demand — BookingList                | [developer.agoda.com — Best Practices & Certification](https://developer.agoda.com/demand/docs/best-practices-certification-process) |
| Agoda Demand — Cancel Bookings            | [developer.agoda.com — Cancel Bookings](https://developer.agoda.com/demand/docs/cancel-bookings)                   |
| Google — Batch API conventions            | [cloud.google.com — Batch design](https://cloud.google.com/apis/design/batch)                                      |
| JSON:API — pagination & links             | [jsonapi.org — Pagination](https://jsonapi.org/format/#fetching-pagination)                                        |
| IETF — Idempotency-Key                    | [datatracker.ietf.org — Idempotency-Key draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key/) |
| IETF — RFC 9110 (ETag / If-Match)         | [rfc-editor.org — RFC 9110 §8.8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.8.3)                           |
| IETF — RFC 9457 (errors)                  | [rfc-editor.org — RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)                                                |
| W3C — Trace Context                       | [w3.org — Trace Context](https://www.w3.org/TR/trace-context/)                                                     |
| ISO 4217 (currency)                       | [iso.org — ISO 4217](https://www.iso.org/iso-4217-currency-codes.html)                                             |


| Method | Path                                  | Standard message                              |
|--------|---------------------------------------|-----------------------------------------------|
| `GET`  | `/bookings`                           | OpenTravel `OTA_ReadRQ` · Agoda `bookinglist` |
| `GET`  | `/bookings/{id}`                      | OpenTravel `OTA_ResRetrieveRQ` · Agoda `bookingdetail` |
| `GET`  | `/bookings/{id}/cancel-preview`       | OpenTravel `OTA_CancelRQ` (preview)           |
| `POST` | `/search`                             | OpenTravel `OTA_AirHotelInquiryRQ` (cross)    |

!!! info "Batch booking — not provided"
    The Sun OTA API does **not** expose a `POST /bookings/batch` endpoint, because
    no major OTA standard (OpenTravel, IATA NDC, Amadeus, Booking.com, Agoda, Expedia)
    defines one. Booking creation is per-product and per-call, each with its own
    `Idempotency-Key`. To create N bookings, issue N concurrent POSTs in parallel —
    this is the pattern used by [Stripe](https://docs.stripe.com/api/idempotent_requests)
    and every authoritative travel-distribution standard.

All endpoints require `Authorization: Bearer {jwt}`.

---

## GET /bookings

List bookings with filters and pagination.

### Query parameters

| Parameter         | Type     | Required | Standard origin                                            |
|-------------------|----------|----------|------------------------------------------------------------|
| `status`          | enum     | optional | `ON_HOLD` \| `CONFIRMED` \| `CANCELLED`                    |
| `productType`     | enum     | optional | `HOTEL` \| `FLIGHT` \| `TICKET` \| `COMBO` \| `PRODUCT_POST` |
| `partnerOrderRef` | string   | optional | OpenTravel `BookingRef[@Type=RESELLER]`                    |
| `bookingCode`     | string   | optional | Sun booking code (e.g. `SGR-2607-000123`)                  |
| `createdFrom` / `createdTo` | datetime | optional | ISO 8601 datetime range                          |
| `updatedSince`    | datetime | optional | Stripe `created[gte]` pattern — delta sync                 |
| `changeType`      | enum     | optional | `CREATED` \| `MODIFIED` \| `CANCELLED` (with `updatedSince`) |
| `currency`        | string   | optional | ISO 4217 filter                                            |
| `page` / `pageSize` | int    | optional | Standard pagination                                        |
| `sortBy`          | enum     | optional | `createdAt` \| `updatedAt` \| `totalPayment`               |
| `sortOrder`       | enum     | optional | `asc` \| `desc`                                            |

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      {
        "id": "7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
        "bookingCode": "SGR-2607-000123",
        "partnerOrderRef": "ABC-2026-001",
        "status": "CONFIRMED",
        "paymentStatus": "PAID",
        "productType": "HOTEL",
        "summary": "Novotel Da Nang · 2 nights · 2 adults + 1 child",
        "totalPayment": { "amount": 1500000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.500.000 ₫" },
        "currency": "VND",
        "changeType": "CREATED",
        "previousStatus": null,
        "audit": { "createdAt": "2026-05-29T08:04:33.793Z", "updatedAt": "2026-05-29T08:05:00.000Z", "version": 2 }
      },
      {
        "id": "fbb9c10c-5e21-4b88-9f0a-2c1d8e6b4a55",
        "bookingCode": "SGR-FLT-2607-001",
        "partnerOrderRef": "ABC-2026-001",
        "status": "ON_HOLD",
        "paymentStatus": "PENDING",
        "productType": "FLIGHT",
        "summary": "VN215 SGN→DAD · VN216 DAD→SGN · 3 pax",
        "totalPayment": { "amount": 2650000, "currency": "VND", "minorUnits": 0, "displayAmount": "2.650.000 ₫" },
        "currency": "VND",
        "changeType": "CREATED",
        "previousStatus": null,
        "audit": { "createdAt": "2026-05-29T08:04:33.793Z", "updatedAt": "2026-05-29T08:04:33.793Z", "version": 1 }
      }
    ],
    "totalCount": 42
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "aab85f64-5717-4562-b3fc-2c963f66afc1",
    "traceId":   "ab092f3577b34da6a3ce929d0e0e5555",
    "timestamp": "2026-05-29T09:00:00.000Z",
    "pagination": {
      "page": 1, "pageSize": 20, "totalItems": 42, "totalPages": 3,
      "hasNext": true, "hasPrevious": false, "nextCursor": "eyJwYWdlIjoyfQ==", "prevCursor": null
    },
    "sort":   { "sortBy": "createdAt", "sortOrder": "desc" },
    "filter": { "appliedFilters": { "status": "CONFIRMED", "updatedSince": "2026-05-29T00:00:00Z" } }
  },
  "links": {
    "self":     "/api/v2/bookings?status=CONFIRMED&page=1&pageSize=20",
    "first":    "/api/v2/bookings?status=CONFIRMED&page=1&pageSize=20",
    "previous": null,
    "next":     "/api/v2/bookings?status=CONFIRMED&page=2&pageSize=20",
    "last":     "/api/v2/bookings?status=CONFIRMED&page=3&pageSize=20"
  }
}
```

| Field             | Standard origin                                              |
|-------------------|--------------------------------------------------------------|
| `items[].id`      | OpenTravel `UniqueID[@Type=14]/@ID`                          |
| `items[].bookingCode` | OpenTravel `HotelReservationID[@Type=14]`                |
| `items[].status`  | OpenTravel `ResStatus` mapped to Sun lifecycle               |
| `items[].changeType` | Sun: `CREATED` \| `MODIFIED` \| `CANCELLED` (delta sync) |
| `items[].previousStatus` | Status before the change (for `MODIFIED`/`CANCELLED`) |
| `items[].summary` | Sun convenience — human-readable description                 |

---

## GET /bookings/{id}

Full booking detail (returns the product-typed shape — hotel/flight/ticket/combo/product-post).

### Response — `200 OK` (hotel booking example)

```json
{
  "data": {
    "id": "7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-2607-000123",
    "partnerOrderRef": "ABC-2026-001",
    "status": "CONFIRMED",
    "paymentStatus": "PAID",
    "productType": "HOTEL",
    "currency": "VND",
    "paymentCurrencyCode": "VND",
    "subTotal":     { "amount": 1350000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.350.000 ₫" },
    "taxesAndFees": { "amount":  150000, "currency": "VND", "minorUnits": 0, "displayAmount": "150.000 ₫" },
    "totalPayment": { "amount": 1500000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.500.000 ₫" },
    "expireAt": null,
    "confirmedAt": "2026-05-29T08:05:00.000Z",
    "cancelledAt": null,
    "cancelReason": null,
    "bookingItems": {
      "hotels": [
        {
          "hotelId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
          "hotelName": "Novotel Da Nang Premier Han River",
          "checkin": "2026-07-01",
          "checkout": "2026-07-03",
          "nights": 2,
          "rooms": 1,
          "roomTypeName": "Superior City View",
          "ratePlanName": "Best Available Rate",
          "guests": [
            { "firstName": "Anna", "lastName": "Nguyen", "title": "Ms", "isPrimary": true },
            { "firstName": "Minh", "lastName": "Nguyen", "title": "Mr", "isPrimary": false }
          ]
        }
      ],
      "flights": [],
      "tickets": [],
      "combo": [],
      "productPosts": []
    },
    "contact": {
      "firstName": "Anna",
      "lastName": "Nguyen",
      "email": "anna.nguyen@example.com",
      "phone": "+84901234567",
      "country": "VN"
    },
    "note": "Late check-in around 23:00",
    "saleContext": { "agentRefId": "AGT-VN-0042", "agentName": "VN Travel Agency", "channel": "WEB", "saler": "anna.staff" },
    "cancellationPolicy": {
      "type": "FREE_CANCELLATION",
      "freeCancellationDeadline": "2026-06-30T23:59:59+07:00",
      "penalties": []
    },
    "audit": {
      "createdAt": "2026-05-29T08:04:33.793Z",
      "createdBy": "ota-partner-abc",
      "updatedAt": "2026-05-29T08:05:00.000Z",
      "updatedBy": "ota-partner-abc",
      "version": 2
    }
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "bab85f64-5717-4562-b3fc-2c963f66afc2",
    "traceId":   "bb092f3577b34da6a3ce929d0e0e6666",
    "timestamp": "2026-05-29T09:00:00.000Z"
  },
  "links": {
    "self":          "/api/v2/bookings/7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "cancelPreview": "/api/v2/bookings/7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55/cancel-preview",
    "vouchers":      "/api/v2/bookings/7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55/vouchers"
  }
}
```

Response header: `ETag: "v2"` per [RFC 9110 §8.8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.8.3) — pass as `If-Match` on cancel for optimistic concurrency.

| Field                        | Standard origin                                            |
|------------------------------|------------------------------------------------------------|
| `bookingItems.hotels[]`      | Sun: per-product detailed line-items (one of the 5 arrays populated based on `productType`) |
| `bookingItems.flights[]`     | Same shape as `/flights/book` response `data.itinerary` + `data.passengers` |
| `bookingItems.tickets[]`     | Same shape as `/tickets/book` response `data.items`        |
| `bookingItems.combo[]`       | Combo-level summary                                        |
| `bookingItems.productPosts[]`| Voucher items                                              |
| `cancellationPolicy`         | OpenTravel `CancelPenalty` (booking-level)                 |

### Errors

| HTTP | `code`              |
|------|---------------------|
| 404  | `BOOKING_NOT_FOUND` |

---

## GET /bookings/{id}/cancel-preview

Preview cancellation fees **without** executing cancellation.

> **Standard:** [OpenTravel `OTA_CancelRQ` with `Verification` (preview mode)](https://opentravel.org/) ·
> [Agoda Cancel preview](https://developer.agoda.com/demand/docs/cancel-bookings) (two-step pattern mandate).

### Response — `200 OK`

```json
{
  "data": {
    "bookingId": "7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-2607-000123",
    "currentStatus": "CONFIRMED",
    "canCancel": true,
    "cancellationDeadlines": {
      "freeUntil":    "2026-06-24T23:59:59+07:00",
      "partialUntil": "2026-06-29T23:59:59+07:00"
    },
    "cancelFee":      { "amount":  300000, "currency": "VND", "minorUnits": 0, "displayAmount": "300.000 ₫" },
    "refundAmount":   { "amount": 1200000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.200.000 ₫" },
    "refundExpectedAt": "2026-06-05T00:00:00Z",
    "policy": "Free cancellation up to 7 days before check-in; 20% fee within 7 days; 100% fee within 48 hours.",
    "breakdown": [
      {
        "code": "PARTIAL_REFUND",
        "label": "20% cancellation fee (within 7 days of check-in)",
        "feePercent": 20,
        "amount": { "amount": 300000, "currency": "VND", "minorUnits": 0, "displayAmount": "300.000 ₫" }
      }
    ]
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "cab85f64-5717-4562-b3fc-2c963f66afc3",
    "traceId":   "cb092f3577b34da6a3ce929d0e0e7777",
    "timestamp": "2026-05-29T09:00:00.000Z"
  },
  "links": {
    "self":   "/api/v2/bookings/7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55/cancel-preview",
    "cancel": "/api/v2/hotels/cancel"
  }
}
```

| Field                   | Standard origin                                            |
|-------------------------|------------------------------------------------------------|
| `canCancel`             | Derived from booking state + deadline                      |
| `cancellationDeadlines` | Sun convenience — both `freeUntil` and `partialUntil`      |
| `cancelFee`             | OpenTravel `CancelPenalty/Amount`                          |
| `refundAmount`          | `totalPayment - cancelFee`                                 |
| `refundExpectedAt`      | Sun estimate based on payment-method settlement window     |
| `breakdown[]`           | Per-tier fee rules — useful for UI explanation             |

!!! warning "Required before cancel"
    **Always** display this preview before calling `POST /{type}/cancel`.
    Same requirement as [Agoda's two-step cancel certification mandate](https://developer.agoda.com/demand/docs/cancel-bookings).

---

## POST /search

Cross-product availability search (hotel + flight + ticket in one call).

> **Standard:** [OpenTravel `OTA_AirHotelInquiryRQ`](https://opentravel.org/) — extended for activities.

### Request body

```json
{
  "targets": ["HOTEL", "FLIGHT", "TICKET"],
  "hotel": {
    "checkin": "2026-07-01",
    "checkout": "2026-07-03",
    "adults": 2, "children": 1, "childAges": [7], "rooms": 1
  },
  "flight": {
    "tripType": "ROUND_TRIP",
    "segments": [
      { "origin": "HAN", "destination": "DAD", "departureDate": "2026-07-01", "cabinClass": "ECONOMY" },
      { "origin": "DAD", "destination": "HAN", "departureDate": "2026-07-03", "cabinClass": "ECONOMY" }
    ],
    "passengers": [{ "type": "ADT", "count": 2 }, { "type": "CHD", "count": 1, "ages": [7] }]
  },
  "ticket": {
    "usageDate": "2026-07-02",
    "sunWorldTicketIds": ["11111111-1111-1111-1111-111111111111"],
    "airportCode": "DAD"
  },
  "currency": "VND",
  "locale": "vi-VN"
}
```

### Response — `200 OK`

```json
{
  "data": {
    "sessionId": "XSEARCH-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
    "expiresAt": "2026-05-29T09:30:00.000Z",
    "ttlSeconds": 1800,
    "hotels":  { "hotels": [ /* same as /hotels/availability */ ], "totalCount": 123 },
    "flights": { "sessionId": "FLT-SESS-...", "itineraries": [ /* same as /flights/availability */ ], "totalCount": 45 },
    "tickets": [ /* same as /tickets/availability data.items */ ]
  },
  "meta": { "apiVersion": "2.0", "requestId": "eab85f64-...", "traceId": "eb092f35...", "timestamp": "2026-05-29T08:00:00.000Z" }
}
```

Use `GET /sessions/{sessionId}` to re-fetch the cached session (same response shape).
