## Topics
* [Schema](#schema)
* [List businesses](#list-businesses)
* [Retrieve a Business](#retrieve-a-business)
* [List reviews](#list-reviews)
* [Add review](#add-review)
***

## Schema
The schema defines all the fields that exist for a `business` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `string` | |
| avatar_url  | `string`  | |
| name  | `string`  | |
| description  | `string`  | |
| location  | `string`  | full address as `string` |
| phone_number  | `string`  | |
| email  | `string`  |  |
| credentials  | array of `credential`  | |
| services  | array of  `service`  | |
| showcase | array of `files` | _provide file type format_ |
| rating  | [`rating`](/mdyd-dev/marketplace-wedo-api-documentation/wiki/rating)  | rating object |
| website  | `string` for example `https://wedo.co.nz/` | |

####  `credential` type
| Field name  | Type | Description |
| --- | --- | --- |
| id | `string` | |
| name  | `string`  | |
| attachment_url  | `string` | |

####  `service` type
| Field name  | Type | Description |
| --- | --- | --- |
| id | `string` | |
| name  | `string`  | |
| subservices | array of `service` | |

***

## List businesses
### Arguments
| Name  | Description |
| --- | --- | 
| page | Current page of the collection. Default: `1` |
| per_page | Maximum number of items to be returned in result set. Default: `20` |
| search | Limit results to those matching a string. |
| order | Order sort attribute ascending or descending. `desc` or `asc`. Default: `desc` |
| orderby | Sort collection by object attribute. Default: `created_at`. One of: _provide proper fields_ |

### Definition

**GET /api/v1/businesses**

### Example Request
`$ curl https://wedo.co.nz/api/v1/businesses?page=3&per_page=25`


### Example response
```
{
  "total_items_count": 23,
  "items": [
    {
      "id": "6",
      "avatar_url": "https://some-avatar.png",
      ...
     "website": "https://wedo.co.nz/"
    },
    {
      "id": "9",
      "avatar_url": "https://another-avatar.png",
      ...
      "website": "https://wedo.co.nz/"        
    }
  ]
}
```

***


## Retrieve a Business

### Arguments
| Name  | Description |
| --- | --- | 
| id | Unique id for the business |

### Definition

**GET /api/v1/businesses/\<id\>**

### Example Request
`$ curl https://wedo.co.nz/api/v1/businesses/<id>`


### Example response

```
{
  "id": "6",
  "avatar_url": "https://some-avatar.png",
   ...
  "website": "https://wedo.co.nz/"
}
```

***
## List reviews

### Review schema
The schema defines all the fields that exist for a `review` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `string` | |
| reviewer_avatar  | `string` | |
| reviewer_name  | `string` | |
| review_content  | `string` | |
| reviewer_city  | `string` | |
| rate | `integer` |
| comment | `text` |

### Arguments
| Name  | Description |
| --- | --- | 
| page | Current page of the collection. Default: `1` |
| per_page | Maximum number of items to be returned in result set. Default: `20` |
| search | Limit results to those matching a string. |
| order | Order sort attribute ascending or descending. `desc` or `asc`. Default: `desc` |
| orderby | Sort collection by object attribute. Default: `created_at`. One of: _provide proper fields_ |

### Definition

**GET /api/v1/businesses/\<id\>/reviews**

### Example Request
`$ curl https://wedo.co.nz/api/v1/businesses/\<id\>/reviews?page=3&per_page=25`

### Example response
```
{
  "total_items_count": 23,
  "items": [
    {
      "id": "6",
      "reviewer_avatar": "https://some-avatar.png",
      ...
     "rate": 3
    },
    {
      "id": "9",
      "reviewer_avatar": "https://another-avatar.png",
      ...
      "rate": 4     
    }
  ]
}
```

***

## Add review
Add seeker review to provider.

### Arguments
| Name  | Description |
| --- | --- | 
| rate | `integer` |
| comment | `text` |

### Definition

**POST /api/v1/businesses/\<id\>/reviews**

### Example Request
`$ curl -X POST https://wedo.co.nz/api/v1/businesses/\<id\>/reviews`

### Example response
```
{
  "review_id": "6"  
}
```

***
