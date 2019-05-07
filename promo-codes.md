## Topics
* [Schema](#schema)
* [Get promo code info](#get-promo-code-info)

***
## Schema
The schema defines all the fields that exist for a `promo-code` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `string` | |
| promo_code  | `object`  | |
| errors  | `object`  | |
| only_with_top_up  | `boolean` | |

***

## List matched providers
Retrieve 5 best `matched providers` for `job` described by ID

### Definition

**GET /api/v1/promo-codes/\<id\>**

### Example Request
`$ curl https://wedo.co.nz/api/v1/promo-codes/123
***