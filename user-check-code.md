## Check verification code
Sends sms with verification code to current user

### Arguments
| Name  | Description |
| --- | --- | 
| type  | `string`:  `mobile` or `email` |
| code  | `string` |

### Definition

**PUT /api/v1/user/check-code**

### Example Request
`$ curl -X PUT https://wedo.co.nz/api/v1/user/check-code`

### Response
`true` when code is valid 

`false` when code is invalid

***