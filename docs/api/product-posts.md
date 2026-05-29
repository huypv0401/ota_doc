# Product Posts API

Vouchers, experiences, and lifestyle products (catalogue + booking).

## Standards & References used on this page

| Standard                                  | Canonical doc URL                                                                                                  |
|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Stripe — Products                         | [docs.stripe.com — Products](https://docs.stripe.com/api/products) · [List products](https://docs.stripe.com/api/products/list) · [Retrieve product](https://docs.stripe.com/api/products/retrieve) |
| Stripe — Prices (variants)                | [docs.stripe.com — Prices](https://docs.stripe.com/api/prices) · [List prices](https://docs.stripe.com/api/prices/list) |
| Stripe — Checkout Sessions                | [docs.stripe.com — Checkout Sessions create](https://docs.stripe.com/api/checkout/sessions/create)                  |
| Stripe — Payment Intents                  | [docs.stripe.com — Payment Intents](https://docs.stripe.com/api/payment_intents) · [Create](https://docs.stripe.com/api/payment_intents/create) · [Confirm](https://docs.stripe.com/api/payment_intents/confirm) · [Cancel](https://docs.stripe.com/api/payment_intents/cancel) · [Idempotent requests](https://docs.stripe.com/api/idempotent_requests) |
| Stripe — Payment Intents guide            | [docs.stripe.com — Payment Intents guide](https://docs.stripe.com/payments/payment-intents)                        |
| Shopify — Product Variants                | [shopify.dev — ProductVariant](https://shopify.dev/docs/api/storefront/latest/objects/ProductVariant)              |
| Klook — Voucher patterns                  | [klook.gitbook.io — OpenAPI](https://klook.gitbook.io/openapi)                                                      |
| IETF — Idempotency-Key                    | [datatracker.ietf.org — Idempotency-Key draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key/) |
| IETF — RFC 9111 (Caching)                 | [rfc-editor.org — RFC 9111](https://www.rfc-editor.org/rfc/rfc9111)                                                |
| BCP 47 (language tag)                     | [rfc-editor.org — RFC 5646](https://www.rfc-editor.org/rfc/rfc5646)                                                |
| ISO 4217 (currency)                       | [iso.org — ISO 4217](https://www.iso.org/iso-4217-currency-codes.html)                                             |


| Method | Path                                              | Standard reference                                |
|--------|---------------------------------------------------|---------------------------------------------------|
| `GET`  | `/product-posts`                                  | Stripe `GET /v1/products`                         |
| `GET`  | `/product-posts/{id}`                             | Stripe `GET /v1/products/{id}`                    |
| `GET`  | `/product-posts/{productId}/variants`             | Stripe `GET /v1/prices?product={id}`              |
| `POST` | `/product-posts/confirm-price`                    | Stripe `POST /v1/checkout/sessions`               |
| `POST` | `/product-posts/book`                             | Stripe `POST /v1/payment_intents` (manual capture)|
| `POST` | `/product-posts/confirm`                          | Stripe `POST /v1/payment_intents/{id}/confirm`    |
| `POST` | `/product-posts/cancel`                           | Stripe `POST /v1/payment_intents/{id}/cancel`     |

All endpoints require `Authorization: Bearer {jwt}`.

---

## GET /product-posts

List product posts with optional category / tag filters.

> **Standard:** [Stripe `GET /v1/products`](https://docs.stripe.com/api/products/list).

!!! warning "Roadmap — fields planned for v2.1"
    **Response — planned:**
    `items[].categories[]` (with id + name) ·
    `items[].filterTags[]` (with id + name) ·
    `items[].audit.{createdAt, updatedAt, version}` ·
    `meta.filter.appliedFilters`

### Query parameters

| Parameter      | Type   | Required | Standard origin                              |
|----------------|--------|----------|----------------------------------------------|
| `category`     | string | optional | From `/master-data/product-posts/categories` |
| `filterTag`    | string | optional | From `/master-data/product-posts/filter-tags`|
| `keyword`      | string | optional | Stripe `name` substring                      |
| `postType`     | int    | optional | `0` = voucher, `1` = experience              |
| `locale`       | string | optional | BCP 47                                       |
| `page` / `pageSize` | int | optional | Standard pagination                       |
| `sortBy`       | enum   | optional | `name` \| `priceFrom` \| `createdAt`         |
| `sortOrder`    | enum   | optional | `asc` \| `desc`                              |

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      {
        "id": "22222222-2222-2222-2222-222222222222",
        "code": "SPA-BANA-001",
        "name": "Sun World Ba Na Spa Package",
        "slug": "sun-world-bana-spa-package",
        "shortDescription": "Relaxing aromatherapy with mountain view",
        "postType": 0,
        "categories": [
          { "id": "cat-spa", "name": "Spa & Wellness" }
        ],
        "filterTags": [
          { "id": "tag-couple", "name": "For couples" }
        ],
        "priceFrom": { "amount": 800000, "currency": "VND", "minorUnits": 0, "displayAmount": "800.000 ₫" },
        "thumbnailUrl": "https://media.sunplatform.example/product-posts/spa-bana-001-thumb.jpg",
        "audit": { "createdAt": "2024-08-01T00:00:00Z", "updatedAt": "2026-05-20T00:00:00Z", "version": 5 }
      }
    ],
    "totalCount": 47
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "8ab85f64-5717-4562-b3fc-2c963f66afc1",
    "traceId":   "8b092f3577b34da6a3ce929d0e0e4444",
    "timestamp": "2026-05-29T08:00:00.000Z",
    "pagination": {
      "page": 1, "pageSize": 20, "totalItems": 47, "totalPages": 3,
      "hasNext": true, "hasPrevious": false, "nextCursor": "eyJwYWdlIjoyfQ==", "prevCursor": null
    },
    "sort":   { "sortBy": "createdAt", "sortOrder": "desc" },
    "filter": { "appliedFilters": { "category": "spa", "postType": 0 } }
  },
  "links": {
    "self":     "/api/v2/product-posts?page=1&pageSize=20&category=spa",
    "first":    "/api/v2/product-posts?page=1&pageSize=20&category=spa",
    "previous": null,
    "next":     "/api/v2/product-posts?page=2&pageSize=20&category=spa",
    "last":     "/api/v2/product-posts?page=3&pageSize=20&category=spa"
  }
}
```

| Field           | Standard origin                                       |
|-----------------|-------------------------------------------------------|
| `id`            | Stripe `Product.id`                                   |
| `code`          | Stripe `Product.metadata.sku`                         |
| `name` / `slug` | Stripe `Product.name` + URL-safe slug                 |
| `postType`      | Sun: `0` = voucher, `1` = experience                  |
| `categories[]`  | Sun internal taxonomy                                 |
| `filterTags[]`  | Sun internal taxonomy                                 |
| `priceFrom`     | Lowest `Price.unit_amount` for the product            |
| `audit.*`       | Sun `AuditMeta`                                       |

---

## GET /product-posts/{id}

Full product detail.

> **Standard:** [Stripe `GET /v1/products/{id}`](https://docs.stripe.com/api/products/retrieve). Extension: CMS content (sections, media, FAQs, translations) is Sun-specific.

### Response — `200 OK`

```json
{
  "data": {
    "id": "22222222-2222-2222-2222-222222222222",
    "code": "SPA-BANA-001",
    "name": "Sun World Ba Na Spa Package",
    "slug": "sun-world-bana-spa-package",
    "shortDescription": "Relaxing aromatherapy with mountain view",
    "description": "Full rich description ...",
    "postType": 0,
    "items": [
      { "productId": "p-001", "productName": "Aromatherapy 60-min" },
      { "productId": "p-002", "productName": "Hot Stone 90-min" }
    ],
    "categories":  [{ "id": "cat-spa", "name": "Spa & Wellness" }],
    "filterTags":  [{ "id": "tag-couple", "name": "For couples" }],
    "priceFrom":   { "amount": 800000, "currency": "VND", "minorUnits": 0, "displayAmount": "800.000 ₫" },
    "thumbnailUrl": "https://media.sunplatform.example/product-posts/spa-bana-001-thumb.jpg",
    "mediaFiles": [
      { "id": "med-1", "type": "IMAGE", "url": "https://media.sunplatform.example/product-posts/spa-bana-001/01.jpg", "displayOrder": 1, "isMain": true },
      { "id": "med-2", "type": "VIDEO", "url": "https://media.sunplatform.example/product-posts/spa-bana-001/video.mp4", "displayOrder": 2 }
    ],
    "sections": [
      { "id": "sec-1", "title": "What's included", "content": "<ul><li>60-min massage</li><li>Welcome drink</li></ul>", "displayOrder": 1 },
      { "id": "sec-2", "title": "What to bring",   "content": "<p>Bathing suit and slippers.</p>",                       "displayOrder": 2 }
    ],
    "faqs": [
      { "id": "faq-1", "question": "Can I cancel?",       "answer": "Yes, up to 24h before the appointment.", "displayOrder": 1 },
      { "id": "faq-2", "question": "Is parking included?","answer": "Yes, free parking on-site.",              "displayOrder": 2 }
    ],
    "translations": [
      { "locale": "en-US", "name": "Sun World Ba Na Spa Package", "shortDescription": "..." },
      { "locale": "ko-KR", "name": "선월드 바나 스파 패키지",         "shortDescription": "..." }
    ],
    "audit": { "createdAt": "2024-08-01T00:00:00Z", "createdBy": "admin", "updatedAt": "2026-05-20T00:00:00Z", "updatedBy": "admin", "version": 5 }
  },
  "meta": { "apiVersion": "2.0", "requestId": "9ab85f64-...", "traceId": "9b092f35...", "timestamp": "2026-05-29T08:00:00.000Z" }
}
```

Cached with `Cache-Control: private, max-age=60` per [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111).

---

## GET /product-posts/{productId}/variants

List bookable variants for a product.

> **Standard:** [Stripe `GET /v1/prices?product={id}`](https://docs.stripe.com/api/prices/list) — one Product → many Prices/Variants.

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      {
        "id": "v-spa-60",
        "code": "SPA-60",
        "name": "60-minute Aromatherapy",
        "shortDescription": "Light aromatherapy massage",
        "price":        { "amount": 800000, "currency": "VND", "minorUnits": 0, "displayAmount": "800.000 ₫" },
        "compareAtPrice": { "amount": 1000000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.000.000 ₫" },
        "attributes": [
          { "key": "duration_min",      "value": "60" },
          { "key": "therapist_gender",  "value": "any" },
          { "key": "private_room",      "value": "true" }
        ],
        "redemptionMethod": "DIGITAL",
        "deliveryFormat": "QRCODE",
        "minQuantity": 1,
        "maxQuantity": 4,
        "availability": { "status": "AVAILABLE", "remainingCount": null }
      },
      {
        "id": "v-spa-90",
        "code": "SPA-90",
        "name": "90-minute Hot Stone",
        "shortDescription": "Hot stone therapy",
        "price":        { "amount": 1200000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.200.000 ₫" },
        "compareAtPrice": null,
        "attributes": [
          { "key": "duration_min",      "value": "90" },
          { "key": "therapist_gender",  "value": "any" }
        ],
        "redemptionMethod": "DIGITAL",
        "deliveryFormat": "QRCODE",
        "minQuantity": 1,
        "maxQuantity": 4,
        "availability": { "status": "AVAILABLE", "remainingCount": null }
      }
    ]
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

---

## POST /product-posts/confirm-price

Lock in price for selected variants.

> **Standard:** [Stripe Checkout Session — Create](https://docs.stripe.com/api/checkout/sessions/create).

### Request body

```json
{
  "items": [
    {
      "productPostId":     "22222222-2222-2222-2222-222222222222",
      "productId":         "p-001",
      "productVariantId":  "v-spa-60",
      "quantity": 2,
      "usageDate": "2026-07-01"
    }
  ],
  "currency": "VND",
  "locale": "vi-VN"
}
```

### Response — `200 OK`

```json
{
  "data": {
    "quoteId": "QUOTE-PP-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
    "items": [
      {
        "productPostId":   "22222222-2222-2222-2222-222222222222",
        "productId":       "p-001",
        "productVariantId":"v-spa-60",
        "quantity": 2,
        "unitPrice":  { "amount": 800000, "currency": "VND", "minorUnits": 0 },
        "lineTotal":  { "amount": 1600000, "currency": "VND", "minorUnits": 0 },
        "priceCodes": [{ "id": "pc-001", "type": "STANDARD" }]
      }
    ],
    "pricing": {
      "subTotal":     { "amount": 1600000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.600.000 ₫" },
      "taxesAndFees": { "amount":       0, "currency": "VND", "minorUnits": 0, "displayAmount": "0 ₫" },
      "totalAmount":  { "amount": 1600000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.600.000 ₫" }
    },
    "priceChanged": false,
    "expiresAt": "2026-05-29T08:22:00.000Z",
    "ttlSeconds": 900
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

### Errors

| HTTP | `code`                                  |
|------|-----------------------------------------|
| 409  | `PRICE_CHANGED`, `VARIANT_UNAVAILABLE`  |

---

## POST /product-posts/book

Create booking. **Requires `Idempotency-Key`.**

> **Standard:** [Stripe `POST /v1/payment_intents`](https://docs.stripe.com/api/payment_intents/create) (manual-capture mode = `ON_HOLD` state).

### Request body

```json
{
  "quoteId": "QUOTE-PP-7f3a91c2-3b04-4d70-9b1c-d44efabd9c2a",
  "amount":  { "amount": 1600000, "currency": "VND", "minorUnits": 0 },
  "contact": {
    "firstName": "Anna",
    "lastName": "Nguyen",
    "email": "anna.nguyen@example.com",
    "phone": "+84901234567",
    "country": "VN"
  },
  "items": [
    {
      "productId":        "p-001",
      "productVariantId": "v-spa-60",
      "quantity": 2,
      "unitPrice":  { "amount": 800000, "currency": "VND", "minorUnits": 0 },
      "usageDate":  "2026-07-01"
    }
  ],
  "languageCode": "vi",
  "partnerOrderRef": "ABC-2026-003",
  "note": "Prefer female therapist",
  "saleContext": { "agentRefId": "AGT-VN-0042", "channel": "WEB" }
}
```

### Response — `201 Created`

```json
{
  "data": {
    "id": "pp-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-PP-2607-001",
    "partnerOrderRef": "ABC-2026-003",
    "status": "ON_HOLD",
    "productType": "PRODUCT_POST",
    "items": [
      {
        "productId":        "p-001",
        "productName":      "Aromatherapy 60-min",
        "productVariantId": "v-spa-60",
        "variantName":      "60-minute Aromatherapy",
        "quantity": 2,
        "unitPrice": { "amount": 800000, "currency": "VND", "minorUnits": 0 },
        "lineTotal": { "amount": 1600000, "currency": "VND", "minorUnits": 0 },
        "usageDate": "2026-07-01"
      }
    ],
    "contact": { "firstName": "Anna", "lastName": "Nguyen", "email": "anna.nguyen@example.com", "phone": "+84901234567", "country": "VN" },
    "pricing": {
      "subTotal":     { "amount": 1600000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.600.000 ₫" },
      "taxesAndFees": { "amount":       0, "currency": "VND", "minorUnits": 0, "displayAmount": "0 ₫" },
      "totalPayment": { "amount": 1600000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.600.000 ₫" }
    },
    "languageCode": "vi",
    "note": "Prefer female therapist",
    "expireAt": "2026-05-29T08:34:33.793Z",
    "ttlSeconds": 1800,
    "audit": { "createdAt": "2026-05-29T08:04:33.793Z", "updatedAt": "2026-05-29T08:04:33.793Z", "version": 1 }
  },
  "meta":  { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." },
  "links": { "self": "/api/v2/bookings/pp-7d3a9c10-...", "confirm": "/api/v2/product-posts/confirm", "cancel": "/api/v2/product-posts/cancel" }
}
```

### Errors

| HTTP | `code`                                              |
|------|-----------------------------------------------------|
| 409  | `IDEMPOTENCY_KEY_CONFLICT`, `PRICE_CHANGED`         |

---

## POST /product-posts/confirm

`ON_HOLD` → `CONFIRMED`. Vouchers issued. **Requires `Idempotency-Key`.**

> **Standard:** [Stripe `POST /v1/payment_intents/{id}/confirm`](https://docs.stripe.com/api/payment_intents/confirm).

### Request body

```json
{ "bookingId": "pp-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55" }
```

### Response — `200 OK`

```json
{
  "data": {
    "id": "pp-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55",
    "bookingCode": "SGR-PP-2607-001",
    "status": "CONFIRMED",
    "paymentStatus": "PAID",
    "vouchersAvailable": true,
    "confirmedAt": "2026-05-29T08:05:30.000Z",
    "audit": { "version": 2 }
  },
  "meta":  { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." },
  "links": { "self": "/api/v2/bookings/pp-7d3a9c10-...", "vouchers": "/api/v2/bookings/pp-7d3a9c10-.../vouchers" }
}
```

---

## POST /product-posts/cancel

### Request body

```json
{ "bookingIds": ["pp-7d3a9c10-5e21-4b88-9f0a-2c1d8e6b4a55"], "reasonCode": "CUST_CHANGE_PLAN" }
```

### Response — `200 OK`

```json
{
  "data": {
    "results": [
      {
        "id": "pp-7d3a9c10-...",
        "bookingCode": "SGR-PP-2607-001",
        "status": "CANCELLED",
        "cancelFee":    { "amount":       0, "currency": "VND", "minorUnits": 0, "displayAmount": "0 ₫" },
        "refundAmount": { "amount": 1600000, "currency": "VND", "minorUnits": 0, "displayAmount": "1.600.000 ₫" },
        "refundExpectedAt": "2026-06-05T00:00:00Z",
        "cancelledAt": "2026-05-29T08:06:00.000Z",
        "audit": { "version": 3 }
      }
    ],
    "summary": { "totalRequested": 1, "totalCancelled": 1, "totalFailed": 0 }
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```
