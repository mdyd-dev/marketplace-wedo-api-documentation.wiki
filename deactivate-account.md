## Topics
* [Deactivate account](#deactivate-account)

***

## Deactivate account
Deactivate account of the current user

### Definition

**PUT /api/v1/user/deactivate-account**

### Example Request
`$ curl -X PATCH -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: MjF8MTU2NTg3NzE0OQ==--1d3293a4af46da9249cf89db4bd8c2ab4b1927d5' "https://wedo-api.staging.oregon.platform-os.com/api/user/deactivate-account"`

### Example response
```
{"errors":null,"result":{"user":{"id":"21"}}}
```

***