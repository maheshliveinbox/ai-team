# API Specification

## Endpoint: [METHOD] [PATH]

### Overview
**Description:** [What this endpoint does]
**Authentication:** [Required / Public]
**Rate Limit:** [X requests/minute]

### Request
```typescript
// Headers
{
  "Authorization": "Bearer <token>",
  "Content-Type": "application/json"
}

// Body (for POST/PUT/PATCH)
{
  "field": "value"
}

// Query Parameters (for GET)
?page=1&limit=20&sort=createdAt&order=desc
```

### Response
```typescript
// 200 OK
{
  "data": { ... },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100
  }
}

// 400 Bad Request
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Description",
    "details": [{ "field": "name", "message": "Required" }]
  }
}

// 401 Unauthorized
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid or expired token"
  }
}
```

### Validation Rules
| Field | Type | Required | Rules |
|-------|------|----------|-------|
| name | string | Yes | 1-100 chars |

### Examples
```bash
# Success
curl -X POST https://api.openclaw.com/api/resource \
  -H "Authorization: Bearer token" \
  -d '{"name": "example"}'
```
