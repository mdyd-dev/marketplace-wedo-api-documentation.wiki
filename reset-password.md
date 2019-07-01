## Sends mail with instructions to reset password
Sends mail with instructions to reset password to current user

### Arguments
| Name  | Description |
| --- | --- | 
| email  | `string` |


### Definition

**PUT /api/v1/user/reset-password**

### Example Request
`$ curl -X PUT https://wedo.co.nz/api/v1/user/reset-password -d '{"email":"user@email.com"}'`

### Example response
```
{
  "result": true
}
```

***