## Sends sms or mail with verification code
Sends sms with verification code to current user

### Arguments
| Name  | Description |
| --- | --- | 
| type  | `mobile` or `email` |

### Definition

**PUT /api/v1/user/send-verification-code**

### Example Request
`$ curl -X PUT https://wedo.co.nz/api/v1/user/send-verification-code`

### Example response
```
{
  "result": true
}
```

***