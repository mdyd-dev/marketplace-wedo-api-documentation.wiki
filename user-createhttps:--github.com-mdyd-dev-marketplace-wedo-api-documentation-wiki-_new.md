## Create new user

### Arguments
| Name  | Description |
| --- | --- | 
| first_name  | |
| email  | |
| password | at least 8 characters |
| profiles -> default -> properties -> verified_mobile_number | NZ correct phone number, for example `+6480012345678` | 
| accept_tos | `boolean`, has to be true to create user | 

### Definition

**POST /api/v1/user/create**

### Example request

`$ curl -X POST  -H 'Accept: application/json' -H 'Content-Type: application/json' -d '{"first_name": "John", "email": "john_doe@example.com", "password": "mypassword", "profiles": { "default": { "properties": { "verified_mobile_number": "+6491234567" } } } }' "https://wedo.staging.oregon.platform-os.com/api/user/create_seeker"`

### Example response

first time:

```
{
  "errors":null,
  "result":{
    "user":  {
      "id":"17",
      "token":"MTd8MTU2NDIzOTkyNw==--483c589f98bd777ca0cd7595b0171cf75732e17e"}
    }
  }
}
```

second time:
```
{"errors":{"email":"This email is already taken"},"result":null}
```
***