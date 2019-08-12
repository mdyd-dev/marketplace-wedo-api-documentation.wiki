## Topics
* [Schema](#schema)
* [Get promo code info](#get-promo-code-info)

***
## Schema
The schema defines all the fields that exist for a `promo-code` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `string` | |
| already_used_count | integer | |
| bonus_credits_cents | integer | Promo code with credits - amount info |
| bonus_credits_percent | `integer` \| `null` | Promo code discount - percentage discount value. Null when `bonus_credits_cents` set |
| code | string | |
| expires_at | `date` \| `null`  | |
| for_users | `boolean` | |
| free_leads | `integer` | Free Leads promocode - how many free leads are with this promocode |
| free_leads_expiration_days | `integer` | Free Leads promo code expiration days |
| is_active | `boolean` | |
| only_with_top_up | `boolean` | Determines if promo code has to be used wit top up (when provider pays for credits) |
| unlimited_use | `boolean` | |
| use_limit | `integer` \| `null` | |
| use_limit_per_user | `integer` \| `null` | |
| user_id | `integer` \| `null` | |

If code is expired, inactive, limit has been reached or invalid by any other way - error will be returned.

***

## Get promo code info
Retrieve promo code info, is it valid or expired, etc.

### Definition

**GET /api/v1/promo-codes/\<id\>**

### Example Request
`$ curl https://wedo.co.nz/api/v1/promo-codes/123

### Example response
```
{
  "id": 23,
  "already_used_count": 0,
  ...
  "user_id": 123
}
```
***