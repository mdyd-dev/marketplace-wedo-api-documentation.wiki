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

**GET /api/v1/promo-codes/**

### Request Body

| Field | Description |
| --- | --- |
| code | code name (String) |
| code_type | `business` or `customer` (String) |

### Example request

```
curl -X GET -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NDk1NTd8MTU2ODk3NjEwMw==--b6fc8509159e6603e0572ec98dc4dbc7441f5b21' -d '{"code": "test123", "code_type": "customer"}' "https://wedo-qa.staging.oregon.platform-os.com/api/promo-codes"
```

### Example response
```
{
  "id":"1757122",
  "code":"test123",
  "is_active":"true",
  "bonus_credits_cents":"100",
  "expires_at":null,
  "user_id":null,
  "unlimited_use":"true",
  "use_limit":null,
  "use_limit_per_user":null,
  "already_used_count":null,
  "for_users":null
}
```
***