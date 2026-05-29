# Master Data API

Reference data lookups: locations, airports, currencies, amenities, etc.
All endpoints are cacheable.

## Standards & References used on this page

| Standard                                  | Canonical doc URL                                                                                                  |
|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| ISO 4217 (currency codes)                 | [iso.org — ISO 4217](https://www.iso.org/iso-4217-currency-codes.html)                                             |
| ISO 3166-1 alpha-2 (country codes)        | [iso.org — ISO 3166](https://www.iso.org/iso-3166-country-codes.html)                                              |
| IATA — Airport / city code directory      | [iata.org — Code Search](https://www.iata.org/en/publications/directories/code-search/)                            |
| IATA — RBD (Reservation Booking Designator) | [iata.org — Industry Services](https://www.iata.org/en/services/finance/clearing-house/)                         |
| IATA NDC — `FareFamilyCode`               | [iata.org — NDC programme](https://www.iata.org/en/programs/airline-distribution/ndc/) · [docs.ndc.one — NDC Messages](https://docs.ndc.one/docs/21_3/ndc-messages.html) |
| OpenTravel — `LocationDetail`             | [opentravel.org](https://opentravel.org/) · [Developer Network — Hotel](https://www.opentraveldevelopersnetwork.com/travel-sector/hotel) |
| OpenTravel — `CancelPenalty` templates    | [opentravel.org](https://opentravel.org/) · [SynXis Pull/Retrieve OTA reference](https://developer.synxis.com/pms/ota/reservation_pull_retrieve) |
| OpenTravel — `CancelReason` enum          | [opentravel.org](https://opentravel.org/)                                                                          |
| HTNG — Amenity Code List                  | [htng.org](https://htng.org/)                                                                                       |
| Stripe — Country Specs (reference data)   | [docs.stripe.com — Country Specs list](https://docs.stripe.com/api/country_specs/list)                             |
| IANA — Time Zone Database                 | [iana.org — Time Zones](https://www.iana.org/time-zones)                                                            |
| BCP 47 (language tag)                     | [rfc-editor.org — RFC 5646](https://www.rfc-editor.org/rfc/rfc5646)                                                |
| IETF — RFC 9111 (Caching)                 | [rfc-editor.org — RFC 9111](https://www.rfc-editor.org/rfc/rfc9111) · [§5.2.2.10 max-age](https://www.rfc-editor.org/rfc/rfc9111#section-5.2.2.10) |
| IETF — RFC 9110 §8.8.3 (ETag)             | [rfc-editor.org — RFC 9110 §8.8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.8.3)                           |
| IETF — RFC 4122 (UUID)                    | [rfc-editor.org — RFC 4122](https://www.rfc-editor.org/rfc/rfc4122)                                                |


| Method | Path                                              | Standard reference                              |
|--------|---------------------------------------------------|-------------------------------------------------|
| `GET`  | `/master-data/locations`                          | OpenTravel `LocationDetail`                     |
| `GET`  | `/master-data/airports`                           | IATA airport-code directory                     |
| `GET`  | `/master-data/currencies`                         | ISO 4217 currency-code list                     |
| `GET`  | `/master-data/hotels/amenities`                   | HTNG Amenity Code List                          |
| `GET`  | `/master-data/hotels/cancellation-policies`       | OpenTravel `CancelPenalty` templates            |
| `GET`  | `/master-data/flights/fare-families`              | IATA NDC `FareFamilyCode` registry              |
| `GET`  | `/master-data/flights/rbds`                       | IATA Reservation Booking Designator             |
| `GET`  | `/master-data/product-posts/categories`           | Sun internal taxonomy                           |
| `GET`  | `/master-data/product-posts/filter-tags`          | Sun internal taxonomy                           |
| `GET`  | `/master-data/bookings/cancellation-reasons`      | OpenTravel `CancelReason` enum                  |

All endpoints share the common pattern below.

---

## Common pattern

### Query parameters

| Parameter         | Type   | Required | Notes                                              |
|-------------------|--------|----------|----------------------------------------------------|
| `keyword`         | string | optional | Substring filter (where applicable)                |
| `locale`          | string | optional | BCP 47. Translated names where available           |
| `page` / `pageSize` | int  | optional | Standard pagination                                |

### Response headers

| Header           | Standard                                       |
|------------------|------------------------------------------------|
| `Cache-Control`  | `public, max-age=300` per [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111) |
| `ETag`           | Per [RFC 9110 §8.8.3](https://www.rfc-editor.org/rfc/rfc9110#section-8.8.3) |
| `X-Request-Id`   | UUID per [RFC 4122](https://www.rfc-editor.org/rfc/rfc4122) |
| `X-Api-Version`  | Sun convention                                 |

---

## GET /master-data/airports

> **Standard:** [IATA Airport Codes directory](https://www.iata.org/en/publications/directories/code-search/).

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      {
        "code": "SGN",
        "name": "Tan Son Nhat International Airport",
        "translatedName": "Sân bay Tân Sơn Nhất",
        "city": "Ho Chi Minh City",
        "cityCode": "SGN",
        "country": "VN",
        "countryName": "Vietnam",
        "timezone": "Asia/Ho_Chi_Minh",
        "latitude": 10.8188,
        "longitude": 106.6520
      },
      {
        "code": "DAD",
        "name": "Da Nang International Airport",
        "translatedName": "Sân bay quốc tế Đà Nẵng",
        "city": "Da Nang",
        "cityCode": "DAD",
        "country": "VN",
        "countryName": "Vietnam",
        "timezone": "Asia/Ho_Chi_Minh",
        "latitude": 16.0438,
        "longitude": 108.1992
      }
    ],
    "totalCount": 86
  },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "10b85f64-5717-4562-b3fc-2c963f66afc1",
    "traceId":   "1c092f3577b34da6a3ce929d0e0e9999",
    "timestamp": "2026-05-29T08:00:00.000Z",
    "pagination": {
      "page": 1, "pageSize": 50, "totalItems": 86, "totalPages": 2,
      "hasNext": true, "hasPrevious": false, "nextCursor": "eyJwYWdlIjoyfQ==", "prevCursor": null
    }
  },
  "links": {
    "self":  "/api/v2/master-data/airports?page=1&pageSize=50",
    "first": "/api/v2/master-data/airports?page=1&pageSize=50",
    "next":  "/api/v2/master-data/airports?page=2&pageSize=50",
    "last":  "/api/v2/master-data/airports?page=2&pageSize=50"
  }
}
```

| Field             | Standard origin                                            |
|-------------------|------------------------------------------------------------|
| `code`            | IATA 3-letter airport code                                 |
| `country`         | ISO 3166-1 alpha-2                                         |
| `timezone`        | IANA Time Zone Database (e.g. `Asia/Ho_Chi_Minh`)          |
| `latitude` / `longitude` | WGS-84 decimal degrees                              |

---

## GET /master-data/currencies

> **Standard:** [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html).

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      { "code": "VND", "numericCode": "704", "name": "Vietnamese Dong", "translatedName": "Đồng Việt Nam", "minorUnits": 0, "symbol": "₫" },
      { "code": "USD", "numericCode": "840", "name": "US Dollar",       "translatedName": "Đô la Mỹ",       "minorUnits": 2, "symbol": "$" },
      { "code": "EUR", "numericCode": "978", "name": "Euro",            "translatedName": "Euro",           "minorUnits": 2, "symbol": "€" },
      { "code": "KRW", "numericCode": "410", "name": "South Korean Won","translatedName": "Won Hàn Quốc",   "minorUnits": 0, "symbol": "₩" },
      { "code": "JPY", "numericCode": "392", "name": "Japanese Yen",    "translatedName": "Yên Nhật",       "minorUnits": 0, "symbol": "¥" }
    ],
    "totalCount": 5
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

| Field         | Standard origin                                            |
|---------------|------------------------------------------------------------|
| `code`        | ISO 4217 3-letter code                                     |
| `numericCode` | ISO 4217 3-digit numeric code                              |
| `minorUnits`  | ISO 4217 decimal places — drives [Money calculations](../integration-flow.md#currencies) |
| `symbol`      | Common display symbol                                      |

---

## GET /master-data/locations

> **Standard:** OpenTravel `LocationDetail`, flattened to REST.

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      {
        "id": "loc-dad",
        "code": "DAD",
        "name": "Da Nang",
        "translatedName": "Đà Nẵng",
        "type": "CITY",
        "parentId": "loc-vn",
        "parentName": "Vietnam",
        "hasChildren": true,
        "childrenCount": 7,
        "country": "VN",
        "latitude": 16.0544,
        "longitude": 108.2022
      },
      {
        "id": "loc-bana",
        "code": "BANA",
        "name": "Ba Na Hills",
        "translatedName": "Bà Nà Hills",
        "type": "LANDMARK",
        "parentId": "loc-dad",
        "parentName": "Da Nang",
        "hasChildren": false,
        "childrenCount": 0,
        "country": "VN",
        "latitude": 15.9977,
        "longitude": 107.9886
      }
    ],
    "totalCount": 245
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

`type` ∈ `{ COUNTRY, REGION, CITY, AIRPORT, LANDMARK }` per OpenTravel `LocationType` enum.

---

## GET /master-data/hotels/amenities

> **Standard:** [HTNG Amenity Code List](https://htng.org/).

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      { "id": "am-001", "code": "POOL",       "name": "Swimming Pool",  "translatedName": "Hồ bơi",     "category": "RECREATION", "icon": "pool" },
      { "id": "am-002", "code": "WIFI",       "name": "Free WiFi",      "translatedName": "WiFi miễn phí", "category": "INTERNET",  "icon": "wifi" },
      { "id": "am-003", "code": "PARKING",    "name": "Free parking",   "translatedName": "Bãi đỗ xe miễn phí", "category": "TRANSPORT", "icon": "parking" },
      { "id": "am-004", "code": "BREAKFAST",  "name": "Breakfast included", "translatedName": "Bao gồm bữa sáng", "category": "FOOD",  "icon": "breakfast" }
    ],
    "totalCount": 42
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

---

## GET /master-data/hotels/cancellation-policies

> **Standard:** OpenTravel `CancelPenalty` templates.

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      {
        "id": "cp-001",
        "code": "FLEX_24H",
        "name": "Flexible — free cancellation up to 24h",
        "type": "FREE_CANCELLATION",
        "freeCancellationHours": 24,
        "penalties": [
          { "fromHoursBefore": 24, "toHoursBefore": 0, "feePercent": 100, "description": "100% fee within 24h" }
        ]
      },
      {
        "id": "cp-002",
        "code": "NON_REFUNDABLE",
        "name": "Non-refundable",
        "type": "NON_REFUNDABLE",
        "freeCancellationHours": 0,
        "penalties": [
          { "fromHoursBefore": null, "toHoursBefore": 0, "feePercent": 100, "description": "Non-refundable" }
        ]
      }
    ],
    "totalCount": 5
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

---

## GET /master-data/flights/fare-families

> **Standard:** [IATA NDC `FareFamilyCode`](https://www.iata.org/en/programs/airline-distribution/ndc/) registry.

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      { "code": "Y", "name": "Economy",         "translatedName": "Phổ thông",     "description": "Standard economy fare with 23kg baggage", "baggageKg": 23 },
      { "code": "W", "name": "Premium Economy", "translatedName": "Phổ thông đặc biệt", "description": "Wider seats + priority boarding",     "baggageKg": 30 },
      { "code": "J", "name": "Business",        "translatedName": "Thương gia",    "description": "Lie-flat seat + lounge access",           "baggageKg": 40 },
      { "code": "F", "name": "First",           "translatedName": "Hạng nhất",     "description": "Private suite + à la carte dining",       "baggageKg": 50 }
    ],
    "totalCount": 4
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

---

## GET /master-data/flights/rbds

> **Standard:** [IATA RBD](https://www.iata.org/en/services/finance/clearing-house/) — airline-industry seat-class codes.

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      { "id": "rbd-y", "code": "Y", "familyCode": "Y", "familyName": "Economy",         "description": "Full-fare economy" },
      { "id": "rbd-b", "code": "B", "familyCode": "Y", "familyName": "Economy",         "description": "Discounted economy" },
      { "id": "rbd-j", "code": "J", "familyCode": "J", "familyName": "Business",        "description": "Full-fare business" },
      { "id": "rbd-c", "code": "C", "familyCode": "J", "familyName": "Business",        "description": "Discounted business" }
    ],
    "totalCount": 4
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

---

## GET /master-data/product-posts/categories

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      { "id": "cat-spa",     "code": "SPA",     "name": "Spa & Wellness", "translatedName": "Spa & Sức khỏe", "parentId": null, "displayOrder": 1 },
      { "id": "cat-fnb",     "code": "FNB",     "name": "Food & Drink",   "translatedName": "Ẩm thực",        "parentId": null, "displayOrder": 2 },
      { "id": "cat-tour",    "code": "TOUR",    "name": "Tours",          "translatedName": "Tour",            "parentId": null, "displayOrder": 3 }
    ],
    "totalCount": 12
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

---

## GET /master-data/product-posts/filter-tags

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      { "id": "tag-couple", "code": "COUPLE", "name": "For couples",   "translatedName": "Cho cặp đôi" },
      { "id": "tag-family", "code": "FAMILY", "name": "Family-friendly","translatedName": "Phù hợp gia đình" },
      { "id": "tag-deal",   "code": "DEAL",   "name": "Hot deals",     "translatedName": "Ưu đãi đặc biệt" }
    ],
    "totalCount": 18
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

---

## GET /master-data/bookings/cancellation-reasons

> **Standard:** OpenTravel `CancelReason` enum, extended with Sun codes.

### Response — `200 OK`

```json
{
  "data": {
    "items": [
      { "code": "CUST_CHANGE_PLAN",    "name": "Customer changed travel plan",  "translatedName": "Khách thay đổi kế hoạch" },
      { "code": "FOUND_BETTER_DEAL",   "name": "Found a better deal elsewhere", "translatedName": "Tìm được ưu đãi tốt hơn" },
      { "code": "EMERGENCY",           "name": "Emergency / illness",           "translatedName": "Sự cố / ốm đau" },
      { "code": "NATURAL_DISASTER",    "name": "Natural disaster",              "translatedName": "Thiên tai" },
      { "code": "FLIGHT_CANCELLED",    "name": "Flight cancelled by airline",   "translatedName": "Chuyến bay bị hủy" },
      { "code": "DUPLICATE_BOOKING",   "name": "Duplicate booking",             "translatedName": "Đặt trùng" },
      { "code": "OTHER",               "name": "Other",                         "translatedName": "Khác" }
    ],
    "totalCount": 7
  },
  "meta": { "apiVersion": "2.0", "requestId": "...", "traceId": "...", "timestamp": "..." }
}
```

Use `code` value in `POST /{type}/cancel` request body `reasonCode` field.

---

## Errors (all master-data endpoints)

| HTTP | `code`                |
|------|-----------------------|
| 401  | `UNAUTHENTICATED`     |
| 429  | `RATE_LIMITED`        |
