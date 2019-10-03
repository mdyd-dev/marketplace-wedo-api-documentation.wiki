## Topics
* [Schema](#schema)
* [List businesses](#list-businesses)
* [Retrieve a Business](#retrieve-a-business)
* [List reviews](#list-reviews)
* [Add review](#add-review)
* [Edit review](#edit-review)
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

**GET /api/businesses**

### Example Request
`$ curl https://wedo.co.nz/api/businesses?page=3&per_page=25`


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

**GET /api/businesses/\<id\>**

### Example Request
`$ curl https://wedo.co.nz/api/businesses/<id>`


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
| id | `String` | |
| created_at | `String` | |
| rating | `String` | number from 1 to 5 |
| first_name | `String` | reviewer first name |
| suburb | `String` | name of suburb where job was done, it contains city name |
| review | `String` | review text |
| user -> default -> id | `String` | reviewer user id |
| user -> default -> avatar -> url | `String` | reviewer user avatar url |
| user -> default -> avatar -> mini | `String` | reviewer user small avatar url |

### Arguments
| Name  | Description |
| --- | --- |
| business_id | `String` | 
| page | Current page of the collection. Default: `1` |
| per_page | Maximum number of items to be returned in result set. Default: `20` |

### Definition

**GET /api/businesses/reviews**

### Example Request
`$ curl https://wedo.co.nz/api/businesses/reviews`

### Example response
Reviews are sorted descending on `created_at`
```
[
  {
    "id": "2702225",
    "created_at": "2019-09-30T07:25:59.516Z",
    "rating": "4",
    "first_name": "seeker-1",
    "suburb": "Auckland CBD",
    "review": null,
    "user": {
      "default": {
        "id": "50658",
        "avatar": {
          "url": "https://uploads.staging.oregon.platform-os.com/instances/963/uploads/images/custom_image/image/9814/image.jpg",
          "mini": "https://uploads.staging.oregon.platform-os.com/instances/963/uploads/images/custom_image/image/9814/mini_image.jpg"
        }
      }
    }
  },
  {
    "id": "2702224",
    "created_at": "2019-09-30T07:25:10.944Z",
    "rating": "5",
    "first_name": "seeker-1",
    "suburb": "Auckland CBD",
    "review": "Great work",
    "user": {
      "default": {
        "id": "50658",
        "avatar": {
          "url": "https://uploads.staging.oregon.platform-os.com/instances/963/uploads/images/custom_image/image/9814/image.jpg",
          "mini": "https://uploads.staging.oregon.platform-os.com/instances/963/uploads/images/custom_image/image/9814/mini_image.jpg"
        }
      }
    }
  }
]
```

***

## Add review
Add seeker review to provider.

### Arguments
| Name  | Description |
| --- | --- | 
| job_id | `String` mandatory |
| rating | `Integer` number from 1 to 5, mandatory |
| review | `String` seeker comment |

### Definition

**POST /api/businesses/reviews**

### Example Request
`$ curl -X POST -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NDk1NTd8MTU3MTEyOTY4OA==--79cc150d2b8c43ef040900d164850537cba641ae' -d '{"job_id":"1187","rating": 5, "review":"Great"}' "https://wedo-qa.staging.oregon.platform-os.com/api/businesses/reviews"`

### Example response
```
{
  "errors": null,
  "result": {
    "model": {
      "id": "2717330"
    }
  }
}
```

***

## Edit review

### Arguments
| Name  | Description |
| --- | --- |
| review_id | `String` mandatory |
| job_id | `String` mandatory |
| rating | `Integer` number from 1 to 5, mandatory |
| review | `String` seeker comment |

### Definition

**PUT /api/businesses/reviews**

### Example Request
`$ curl -X POST -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NDk1NTd8MTU3MTEyOTY4OA==--79cc150d2b8c43ef040900d164850537cba641ae' -d '{"review_id": "2717330","job_id":"1187","rating": 3, "review":"Not so great, on second thought"}' "https://wedo-qa.staging.oregon.platform-os.com/api/businesses/reviews"`

### Example response
```
{
  "errors": null,
  "result": {
    "model": {
      "id": "2717330"
    }
  }
}
```

***
