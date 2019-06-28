## Topics
* [Change password](#change-password)

***

### Arguments
| Name  | Description |
| --- | --- | 
| new_password | `string` min length 8 characters |

## Change password
Change password of current user

### Definition

**PUT /api/v1/user/change-password**

### Example Request
`$ curl -X PUT https://wedo.co.nz/api/v1/user/change-password -d '{"new_password": "some-new-password-123"}'`

### Example response
```
{
  "result": true
}
```

***


