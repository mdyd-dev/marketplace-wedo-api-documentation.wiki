## Topics
* [Schema](#schema)
* [Get received payments list](#get-received-payments-list)

***
## Schema
The schema defines all the fields that exist for a `received-payment` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `integer` |  |
| arrived_at | `datetime` |  |
| amount | `integer`  | in cents |
| payments | array of [`payment-request`](/mdyd-dev/marketplace-wedo-api-documentation/wiki/payment-requests#schema) | |

***

## Get received payments list
Get list of received payments for current user (provider). Grouped as Stripe provides.

### Arguments
| Name  | Description |
| --- | --- | 
| page | Current page of the collection. Default: `1` |
| per_page | Maximum number of items to be returned in result set. Default: `20` |
| order | Order sort attribute ascending or descending. `desc` or `asc`. Default: `desc` |
| orderby | Sort collection by object attribute. Default: `created_at`. One of: _provide proper fields_ |

### Definition

**GET /api/v1/received-payments**

### Example Request
`$ curl https://wedo.co.nz/api/v1/received-payments`

### Example response

```
{
  "total_items_count": 23,
  "items": [
    {
      "id": "6",
      "arrived_at": "2019-06-27T11:12:49.850Z",
      ...
      "payments": [
        {
          "id": 6,
          "amount": 10000,
          ...
          "attachment_url": "https://some-attachment-url.pdf"
        },
        {
          "id": 9,
          "amount": 5000,
          ...
          "attachment_url": null
        }
      ]
    },
    {
      "id": "9",
      "arrived_at": "2019-06-27T11:12:49.850Z",
      ...
      "payments": [
        {
          "id": 6,
          "amount": 10000,
          ...
          "attachment_url": "https://some-attachment-url.pdf"
        },
        {
          "id": 9,
          "amount": 5000,
          ...
          "attachment_url": null
        }
      ]
    }
  ]
}
```

***
