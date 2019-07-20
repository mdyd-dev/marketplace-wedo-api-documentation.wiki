## Authentication

### Definition:

POST /api/user/login

### Request body:

| Field | Description |
| --- | --- |
| email |  |
| password |  |

curl -X POST -H 'Accept: application/json' -H 'Content-Type: application/json' -d '{"email": "user@example.com", "password": "secretpassword"}' "https://wedo.staging.oregon.platform-os.com/api/user/login"

### Response

| Field | Description |
| --- | --- |
| id | unique ID of authenticated user |
| token | token that will be used to authorize any request |
| first_name | `string` |
| last_name | `string` |
| mobile_number |  |
| is_verified | `boolean` |
| avatar_url | `string` \| `null` |

```
{
  "user_id": "123",
  "token": "NnwxNTYyODQ2NjQy--f89a68400148eaa570046fc3f134fbc08c7a0865",
  ...
  "avatar_url": "https://avatar-url-example.jpg"
}
```

Example response:
```
{"id":"6","token":"NnwxNTY0ODQzODk5--cc139f74db7d80e65d6c7350a8bec8db4e414e5e","first_name":"John","last_name":null,"default":{"id":"6","mobile_number":"64211234567","profile_photo":{"url":"https://example.com/thumb_image.jpg"}}}
```

### Errors

***

## Authorization

Use retrieved  `token` to authorize requests sending it via header:

`UserTemporaryToken: <token>`

## Logout

Logs out current user

### Definition:

GET /api/v1/user/logout

## Retrieve user data

Get data of logged in user

### Definition:

GET /api/v1/user

### Response

```
{
  "user_id": "123",
  "first_name": "John",
  ...
  "avatar_url": "https://avatar-url-example.jpg"
}
```
