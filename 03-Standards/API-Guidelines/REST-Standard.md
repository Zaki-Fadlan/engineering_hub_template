# API Guidelines

Standards for designing and implementing RESTful APIs.

## Protocol
- Use HTTP/1.1 or HTTP/2 over TLS (HTTPS).
- Data format: JSON.

## Endpoint Naming
- Use nouns, plural.
- `GET /users` (List users)
- `GET /users/{id}` (Get user detail)
- `POST /users` (Create user)
- `PUT /users/{id}` (Update user)
- `DELETE /users/{id}` (Delete user)

## Status Codes
- `200 OK`: Success.
- `201 Created`: Resource created.
- `400 Bad Request`: Client error (validation).
- `401 Unauthorized`: Authentication missing/invalid.
- `403 Forbidden`: Authenticated but no permission.
- `404 Not Found`: Resource does not exist.
- `500 Internal Server Error`: Server crash.

## Response Format
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "limit": 10
  }
}
```

## Error Format
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email is required."
  }
}
```
