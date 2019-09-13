## Verify user
Checks verification code and verifies user if code is valid

### Arguments
| Name  | Description |
| --- | --- | 
| type  | `string`:  `mobile` or `email` |
| code  | `string` |
| code_id  | `string`: returned by `api/verification/create` |

### Definition

**POST /api/verification/verify-user**

### Example Request
`curl -X POST -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NDk1NTd8MTU2OTU4OTI4OQ==--94d5fcdcbe8221b3080f6eef9af6af634df79bc5' -d '{"code": "998", "code_id": "2084082", "type":"email"}' "https://wedo-qa.staging.oregon.platform-os.com/api/verification/verify-user"`

### Example response
```
{
  "errors":null,
  "result":{
    "user":{"id":"49557"}
  }
}
```

***