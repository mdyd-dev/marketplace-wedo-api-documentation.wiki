## Topics
* [Schema](#schema)
* [List matched providers](#list-matched-providers)

***
## Schema
The schema defines all the fields that exist for a `matched-provider` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `string` | |
| avatar_url  | `string`  | |
| business_name  | `string`  | |
| business_email  | `string`  | |
| business_phone  | `string`  | |
| location  | [`address`](/mdyd-dev/marketplace-wedo-api-documentation/wiki/address)  | address object |
| distance  | `float`  | distance in km |
| quote  | [`quote`](/mdyd-dev/marketplace-wedo-api-documentation/wiki/quote)  | quote object |
| is_interested  | `boolean`  | describes when provider is interested (when bought a lead) |
| is_estimate_requested  | `boolean`  |  |
| has_seen_job  | `boolean`  | describes when provider has seen (displayed it) |
| rating  | [`rating`](/mdyd-dev/marketplace-wedo-api-documentation/wiki/rating)  | rating object |
| seeker_review  | [`review`](/mdyd-dev/marketplace-wedo-api-documentation/wiki/review) \| `null` | review object; Review done by current user (seeker) |


***

## List matched providers
Retrieve up to 25 best `matched providers` for `job` described by ID

### Definition

**GET /api/v1/jobs/\<id\>/matched-providers**

### Example Request
`$ curl https://wedo.co.nz/api/v1/jobs/123/matched-providers

### Example response
```
[
  {
    "id": "123",
    "avatar_url": "https://avatar-url-example.jpg",
    ...
    "rating": {
      "rate": 3.4,
      "ratings": 22
    }
  },
  {
    "id": "124",
    "avatar_url": "https://avatar-url-example.jpg",
    ...
    "rating": {
      "rate": 3.5,
      "ratings": 12
    }
  }
]
```

***