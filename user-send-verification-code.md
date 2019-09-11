## Sends sms or email with verification code
Sends sms or email with verification code to current user


### Definition

**POST /api/verification/create**

### Request body

| Name  | Description |
| --- | --- | 
| type  | `mobile` or `email` |

### Response

| Field | Description |
| --- | --- |
| result->model->id | `string` verification id |
| result->model->user_id | `string` user under verification id |

### Example Request
`curl -X POST -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NDk1NTd8MTU2OTQyMDEwNg==--f8a1dfc996d83f11f30b57d5fe304135285cbbf2' -d '{"type": "mobile"}' "https://wedo-qa.staging.oregon.platform-os.com/api/verification/create"`

### Example response
```
{
  "errors":null,
  "result":{
    "model":{
      "id":"1826536",
      "user_id":"49557"
    }
  }
}
```

***