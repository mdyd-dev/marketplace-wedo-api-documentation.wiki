## Topics
* [Schema](#schema)
* [Set payment](#set-payment)

***
## Schema
The schema defines all the fields that exist for a `promo-code` object.

| Field name  | Type | Description |
| --- | --- | --- |
| amount | `integer` | in cents |
| promo_code_id | `integer` \| `null`  | id of promo code to apply |

***

## Set payment
Add credits to provider account with given amount. Payments are from user default credit card.
Returns error when `amount` or `promo_code_id` is invalid

### Definition

**POST /api/v1/add-credits**

### Example Request
`$ curl -X POST https://wedo.co.nz/api/v1/add-credit`

### Example response
```
{
  "result": true
}
```
***