## Topics
* [Schema](#schema)
* [Get leads list](#get-leads-list)

***
## Schema
The schema defines all the fields that exist for a `top-up` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `integer` |  |
| job_id | `integer` | |
| job_category | `string` | |
| job_subcategory | `string` | |
| job_withdrawn | `boolean` | |
| created_at | `datetime` |  |
| free_leads_count | `integer` |  |
| credits_cents | `integer`  | |

***

## Get leads list
Get list of purchased leads.

### Arguments
| Name  | Description |
| --- | --- | 
| page | Current page of the collection. Default: `1` |
| per_page | Maximum number of items to be returned in result set. Default: `20` |
| order | Order sort attribute ascending or descending. `desc` or `asc`. Default: `desc` |
| orderby | Sort collection by object attribute. Default: `created_at`. One of: _provide proper fields_ |

### Definition

**GET /api/v1/leads**

### Example Request
`$ curl https://wedo.co.nz/api/v1/leads`

### Example response

```
{
  "total_items_count": 23,
  "items": [
    {
      "id": "6",
      "job_id": 1234,
      ...
      "credits_cents": 10000
    },
    {
      "id": "9",
      "job_id": 1235,
      ...
      "credits_cents": 5000
    }
  ]
}
```

***