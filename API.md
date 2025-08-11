# API

> Keep this page concise; link to OpenAPI/JSON schema for full details.

## Base URL
```
https://api.example.com/v1
```

## Auth
- Bearer tokens via `Authorization: Bearer <token>`
- Scopes: <read, write, admin>

## Endpoints
### `POST /jobs`
- **Body:** `{ "input": "..." }`
- **Response:** `202 Accepted` → `{ "job_id": "..." }`
- **Errors:** `400`, `401`, `429`, `500`

### `GET /jobs/:id`
- **Response:** `200` → `{ "status": "queued|running|done|failed" }`

> See also: [[CLI]] for command equivalents.
