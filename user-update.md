## Update user

### Arguments
| Name  | Description |
| --- | --- | 
| first_name  | `string` |
| email  | `string` |
| profiles -> default -> properties -> verified_mobile_number  | `string` |
| profiles -> default -> custom_images -> profile_photo -> raw_image_url  | `string` |

### Definition

**PATCH /api/user/update**

### Example request

`$ curl -X PATCH -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NnwxOTI0OTI0NjQ2--b244825155429ae21414a3e440f10639318d983f' -d '{"first_name": "Jane", "profiles": { "default": { "custom_images": { "profile_photo": { "image": "https://s3-us-west-2.amazonaws.com/uploads.staging.oregon.platform-os.com/uploads%2F3509b456-98f9-479c-a880-949a02336adf%2Fmy_image.jpg" } } } } }' "https://wedo.staging.oregon.platform-os.com/api/user/update"`
### Example response
```
{
  "errors":null,
  "result": {
    "user":{"id":"6","first_name":"Jane"}
  }
}
```
***