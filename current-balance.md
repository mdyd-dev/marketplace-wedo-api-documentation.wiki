## Topics
* [Schema](#schema)
* [Get current balance info](#get-current-balance-info)

***
## Schema
The schema defines all the fields that exist for a `current-balance` object.

| Field name  | Type | Description |
| --- | --- | --- |

| current_balance | `integer` | in cents |

***

## Get current balance info
Retrieve current balance info.

### Definition

**GET /api/v1/current-balance**

### Example Request
`$ curl https://wedo.co.nz/api/v1/current-balance

### Example response
```
{  
  "current_balance": 12300  
}
```
***