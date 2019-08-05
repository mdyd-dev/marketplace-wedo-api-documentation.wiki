## Create user (seeker)

### Arguments
| Name  | Description |
| --- | --- | 
| first_name  | `string` |
| email  | `string` |
| password  | `string` |
| profiles -> default -> properties -> verified_mobile_number  | `string` |
| profiles -> default -> custom_images -> profile_photo -> raw_image_url  | `string` |

### Definition

**POST /api/user/create_seeker**

Example request
$ curl -X POST -H 'Accept: application/json' -H 'Content-Type: application/json' -d '{"first_name": "John", "email": "john_doe@example.com", "password": "mypassword", "profiles": { "default": { "properties": { "verified_mobile_number": "6491234567" } } } }' "https://wedo.staging.oregon.platform-os.com/api/user/create_seeker"

### Example response
```
{
  "errors":null,
  "result": {
    "user":{"id":"6","first_name":"Jane"}
  }
}
```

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