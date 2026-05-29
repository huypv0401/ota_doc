# Pagination & Filtering

List endpoints support page-based pagination, sorting, and filtering.

---

## Pagination Parameters

| Parameter  | Type    | Default | Range   | Description           |
|-----------|---------|---------|---------|------------------------|
| `page`    | integer | 1       | 1–∞     | Page number (1-based)  |
| `pageSize`| integer | 20      | 1–100   | Items per page         |

### Example

```bash
GET /api/v2/bookings?page=2&pageSize=10
```

### Response Metadata

Every paginated response includes a `meta.pagination` object:

```json
{
  "data": { "items": [ ... ] },
  "meta": {
    "apiVersion": "2.0",
    "requestId": "...",
    "pagination": {
      "page": 2,
      "pageSize": 10,
      "totalItems": 42,
      "totalPages": 5,
      "hasNext": true,
      "hasPrevious": true
    }
  },
  "links": {
    "self": "/api/v2/bookings?page=2&pageSize=10",
    "first": "/api/v2/bookings?page=1&pageSize=10",
    "previous": "/api/v2/bookings?page=1&pageSize=10",
    "next": "/api/v2/bookings?page=3&pageSize=10",
    "last": "/api/v2/bookings?page=5&pageSize=10"
  }
}
```

---

## HATEOAS Links

Paginated responses include a `links` object with navigation URLs. Use these
links instead of constructing URLs manually — this protects against future
URL structure changes.

| Link       | Description                        | Present When     |
|------------|------------------------------------|------------------|
| `self`     | Current page URL                   | Always           |
| `first`    | First page URL                     | Always           |
| `previous` | Previous page URL                  | `hasPrevious`    |
| `next`     | Next page URL                      | `hasNext`        |
| `last`     | Last page URL                      | Always           |

---

## Sorting

Some endpoints support sorting via `sortBy` and `sortOrder` query parameters.
When applied, the `meta.sort` object reflects the active sort:

```json
{
  "meta": {
    "sort": {
      "sortBy": "createdAt",
      "sortOrder": "DESC"
    }
  }
}
```

---

## Filtering

Filtered responses include `meta.filter.appliedFilters` reflecting the active
filters:

```json
{
  "meta": {
    "filter": {
      "appliedFilters": {
        "status": "CONFIRMED",
        "productType": "HOTEL"
      }
    }
  }
}
```

### Order List Filters

The `GET /bookings` endpoint supports:

| Parameter      | Type   | Description                                    |
|---------------|--------|------------------------------------------------|
| `status`      | string | Filter by booking status                       |
| `productType` | string | Filter by product type                         |
| `updatedSince`| string | ISO 8601 datetime for delta sync               |
| `changeType`  | string | `CREATED`, `MODIFIED`, or `CANCELLED`          |

---

## Best Practices

1. **Use reasonable page sizes.** Default `pageSize=20` works for most cases.
   Avoid `pageSize=100` unless you need to reduce round-trips.

2. **Follow `links.next`** to iterate through pages rather than incrementing
   `page` manually.

3. **Use `updatedSince` for delta sync** instead of polling the full booking
   list. This reduces load on both sides.

4. **Stop iterating when `hasNext` is `false`** — do not rely on `totalPages`
   alone, as counts may be approximate for very large result sets.
