## Update user

### Arguments
| Name  | Description |
| --- | --- | 
| first_name  | `string` |
| email  | `string` |
| profiles -> default -> properties -> verified_mobile_number  | `string` |
| profiles -> default -> custom_images -> profile_photo -> raw_image_url  | `string` |

### Definition

**PUT /api/v1/user/update**

### Example request

`$ curl -X PATCH -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NnwxNTY0ODMxNDc3--f15b6d3a1c069ccf537b4200162d947714ab5d4d' -d '{"first_name": "Jane"}' "https://wedo.staging.oregon.platform-os.com/api/user/update"`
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