## Topics
* [Schema](#schema)
* [Get limit info](#get-limit-info)

***
## Schema
The schema defines all the fields that exist for a `current-balance` object.

| Field name  | Type | Description |
| --- | --- | --- |
| top_up_limit | `integer` | in cents |

***

## Get limit info
Get value of limit when auto top up is automatically invoken

### Definition

**GET /api/top-up-limit-info**

### Example Request
`$ curl https://wedo.co.nz/api/top-up-limit-info

### Example response
```
{  
  "top_up_limit": 2000  
}
```
***