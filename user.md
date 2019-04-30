## Authentication

### Definition:

POST /api/v1/user/login

?user=user&password=pass

### Response

| Field | Description |
| --- | --- |
| user_id | unique ID of authenticated user |
| token | JWT will be used to authorize any request |

### Errors

***


## Authorization