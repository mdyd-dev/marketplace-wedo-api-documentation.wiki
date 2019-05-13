## Topics
* [Schema](#schema)
* [Set auto top up state](#set-auto-top-up)

***
## Schema
The schema defines all the fields that exist for a `auto-top-up` object.

| Field name  | Type | Description |
| --- | --- | --- |
| amount | `integer` | in cents; `0` = off |

***

## Set auto top up state
Set if there is auto **top up** or not.

### Definition

**PUT /api/v1/auto-top-up**

### Example Request
`$ curl -X PUT https://wedo.co.nz/api/v1/auto-top-up`
***