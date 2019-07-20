## Sends mail with instructions to reset password
Sends mail with instructions to reset password to current user

### Arguments
| Name  | Description |
| --- | --- | 
| properties -> email  | `string` |

### Definition

**PUT /api/v1/user/reset-password**

### Example Request
```
curl -X POST -H 'Accept: application/json' -H 'Content-Type: application/json' -d '{"properties": { "email": "test@example.com"} }' "https://wedo.staging.oregon.platform-os.com/api/user/recover-password"
```

### Example response
```
{"errors":null,
"result":{"model":{"id":"15109"}}}
```

***