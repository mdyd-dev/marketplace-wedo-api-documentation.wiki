## Authentication

### Definition:

POST /api/user/login

### Request body:

| Field | Description |
| --- | --- |
| email |  |
| password |  |

```
curl -X POST -H 'Accept: application/json' -H 'Content-Type: application/json' -d '{"email": "user@example.com", "password": "secretpassword"}' "https://wedo.staging.oregon.platform-os.com/api/user/login"
```

### Response

| Field | Description |
| --- | --- |
| id | unique ID of authenticated user |
| token | token that will be used to authorize any request |
| first_name | `string` |
| last_name | `string` |
| default -> mobile_number | 
| default -> profile_photo -> url | `string` | 
| default -> verified_by_email | `string` | 
| default -> verified_by_mobile | `string` | 

Example response:
```
{
  "id":"6",
  "token":"NnwxNTY0ODQzODk5--cc139f74db7d80e65d6c7350a8bec8db4e414e5e",
  "first_name":"John",
  "last_name":null,
  "default": {
    "mobile_number":"64211234567",
    "profile_photo": {
      "url":"https://example.com/thumb_image.jpg"
    },
    "verified_by_email":null,
    "verified_by_mobile":"true"
  }
}
```

### Errors

***

## Authorization

Use retrieved  `token` to authorize requests sending it via header:

`UserTemporaryToken: <token>`

## Logout

Logs out the current user

### Definition:

GET /api/v1/user/logout

## Retrieve user data

Get data of logged in user

### Definition:

GET /api/user/show

```
curl -H 'UserTemporaryToken: NnwxNTY0ODQ0MjY5--7c5477e3cc06a855dd220c30a5929980c92c7746' "https://wedo.staging.oregon.platform-os.com/api/user/show"
```

### Response

```
{  
  "id":"6",
  "token":"NnwxNTY0ODQzODk5--cc139f74db7d80e65d6c7350a8bec8db4e414e5e",
  "first_name":"John",
  "last_name":null,
  "default":{  
    "mobile_number":"64211234567",
    "profile_photo":{  
      "url":"https://example.com/thumb_image.jpg"
    }
  }
}
```
