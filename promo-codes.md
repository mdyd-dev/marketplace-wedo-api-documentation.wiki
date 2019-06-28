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
| bonus_credits_cents | integer | |
| bonus_credits_percent | `integer` \| `null` | |
| code | string | |
| expires_at | `date` \| `null`  | |
| for_users | `boolean` | |
| free_leads | `integer` | |
| free_leads_expiration_days | `integer` | |
| is_active | `boolean` | |
| only_with_top_up | `boolean` | |
| unlimited_use | `boolean` | |
| use_limit | `integer` \| `null` | |
| use_limit_per_user | `integer` \| `null` | |
| user_id | `integer` \| `null` | |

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