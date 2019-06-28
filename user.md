## Authentication

### Definition:

POST /api/v1/user/login

### Request body:

| Field | Description |
| --- | --- |
| login |  |
| password |  |

### Response

| Field | Description |
| --- | --- |
| user_id | unique ID of authenticated user |
| token | JWT that will be used to authorize any request |
| first_name | `string` |
| last_name | `string` |
| mobile_number |  |
| is_verified | `boolean` |
| avatar_url | `string` \| `null` |

```
{
  "user_id": "123",
  "token": "fgwegfief-edgfgef",
  ...
  "avatar_url": "https://avatar-url-example.jpg"
}
```

### Errors

***

## Authorization

Use retrieved `json web token` to authorize requests sending it via header:

`Authorization: 'Bearer <token>'`

## Logout

Logs out current user

### Definition:

GET /api/v1/user/logout