## Topics
* [Schema](#schema)
* [Get promo code info](#get-promo-code-info)

***
## Schema
The schema defines all the fields that exist for a `promo-code` object.

| Field name  | Type | Description |
| --- | --- | --- |
| amount | `integer` | in cents |
| promo_code_id | `integer` \| `null`  | id of promo code to apply |

***

## Set payment (add credits
Retrieve promo code info, is it valid or expired, etc.

### Definition

**POST /api/v1/add-credits/**

### Example Request
`$ curl POST https://wedo.co.nz/api/v1/add-credit
***