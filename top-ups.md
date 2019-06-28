## Topics
* [Schema](#schema)
* [Get top ups list](#get-top-ups-list)

***
## Schema
The schema defines all the fields that exist for a `top-up` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `integer` |  |
| amount | `integer` | in cents |
| bonus | `integer` | in cents |
| bonus_free_leads_count | `integer` \| `null` | |
| created_at | `datetime` |  |
| payment_id | `string` \| `null` |  |
| promo_code | `object` \| `null`  | [promo code](/mdyd-dev/marketplace-wedo/wiki/promo-codes) used with this top up (if present) |
| invoice_url | `string` \| `null`  |  |

***

## Get top ups list
Get list of purchased top ups.

### Arguments
| Name  | Description |
| --- | --- | 
| page | Current page of the collection. Default: `1` |
| per_page | Maximum number of items to be returned in result set. Default: `20` |
| order | Order sort attribute ascending or descending. `desc` or `asc`. Default: `desc` |
| orderby | Sort collection by object attribute. Default: `created_at`. One of: _provide proper fields_ |

### Definition

**GET /api/v1/top-ups**

### Example Request
`$ curl https://wedo.co.nz/api/v1/top-ups`

### Example response

```
{
  "total_items_count": 23,
  "items": [
    {
      "id": "6",
      "amount": 10000,
      ...
      "invoice_url": "https://url-to-optional-invoice-file.pdf"
    },
    {
      "id": "9",
      "amount": 9000,
      ...
      "invoice_url": null
    }
  ]
}
```

***