## Set auto top up

### Definition
POST /api/user/auto-top-up

### Request body

| Field | Description |
| --- | --- |
| amount | `Integer` amount for top ups (in dollars)|
| enable | `Boolean` |
| disable | `Boolean` |

```
curl -X POST -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NTU5NTV8MTU2OTg0MTQ2MQ==--93393a6dd22bc26a5edc5e83439833961aca0c62' -d '{"enable":true, "amount":1}' "https://wedo-qa.staging.oregon.platform-os.com/api/user/auto-top-up"
```

### Response


| Field | Description |
| --- | --- |
| result -> user -> id | `String` id of the current user|

Example response:
```
  "errors":null,
  "result":{ 
    "user":{ 
      "id":"123"
    }
  }
}
```

### Errors


## Get auto top up info

### Definition
GET /api/user/auto-top-up

```
curl -X GET -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NTU5NTV8MTU2OTg0MTQ2MQ==--93393a6dd22bc26a5edc5e83439833961aca0c62' "https://wedo-qa.staging.oregon.platform-os.com/api/user/auto-top-up"
```

### Response


| Field | Description |
| --- | --- |
| provider -> auto_top_up_enabled | `Boolean`|
| provider -> auto_top_up_amount_cents | `Boolean`|

Example response:
```
  "errors":null,
  "provider":{ 
    "auto_top_up_enabled":"true",
    "auto_top_up_amount_cents": "100"
  }
}
```

### Errors
