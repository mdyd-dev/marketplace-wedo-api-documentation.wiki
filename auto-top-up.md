## Topics
* [Schema](#schema)
* [Set auto top up](#set-auto-top-up)

***
## Schema
The schema defines all the fields that exist for a `auto-top-up` object.

| Field name  | Type | Description |
| --- | --- | --- |
| state | `boolean` |  |
| amount | `integer` | in cents |

***

## Set auto top up
Set if there is auto **top up** active with given amount or not.

### Definition

**PUT /api/v1/auto-top-up**

### Example Request
`$ curl -X PUT https://wedo.co.nz/api/v1/auto-top-up`

### Example response
```
{
  "result": true
}
```
***