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

### Definition

**GET /api/v1/top-ups**

### Example Request
`$ curl https://wedo.co.nz/api/v1/top-ups`
***