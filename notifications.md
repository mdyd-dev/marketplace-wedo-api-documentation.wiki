## Topics
* [Schema](#schema)
* [List notifications](#list-notifications)
* [Retrieve a Notification](#retrieve-a-notification)
* [Mark as read](#mark-as-read)
* [Mark all as read](#mark-all-as-read)
* [Get unread count](#get-unread-count)
***

## Schema
The schema defines all the fields that exist for a `notification` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `string` | |
| actor  | `ActivityObject`  | |
| content  | `string`  | |
| icon  | `string`  | |
| object  | `ActivityObject`  |  |
| summary  | `string`  | |
| published  | `datetime`  |  |
| read  | `boolean`  |  |
| type  | `string`  | `Remove` \|  `Create` |
| uuid  | `string`  | |


####  `ActivityObject` type
| Field name  | Type | Description |
| --- | --- | --- |
| id | `string` | |
| name  | `string`  | |
| type  | `string` | `Person` \| `wedo/Job` |


***

## List notifications
### Arguments
| Name  | Description |
| --- | --- | 
| page | Current page of the collection. Default: `1` |
| per_page | Maximum number of items to be returned in result set. Default: `20` |
| order | Order sort attribute ascending or descending. `desc` or `asc`. Default: `desc` |
| orderby | Sort collection by object attribute. Default: `published`. One of: _provide proper fields_ |

### Definition

**GET /api/v1/notifications**

### Example Request
`$ curl https://wedo.co.nz/api/v1/notifications?page=3&per_page=25`


### Example response
```
{
  "total_items_count": 23,
  "items": [
    {
      "id": "ActivityStreams::Activity.338618",
      "uuid": "81ae2e7a-ff5a-4264-954b-31b79bba65ce",
      "type": "Remove",
      "actor": {
        "id": "User.128526",
        "name": "Kristina",
        "type": "Person"
      },
      "object": {
        "name": "Job",
        "type": "wedo/Job",
        "id": "Transactable.38634"
      },
      "icon": "withdraw",
      "content": "Kristina withdrew. Job is now closed",
      "summary": "Seeker withdrew job",
      "url": "/jobs/38634",
      "published": "2019-07-05T08:32:34+00:00",
      "read": false
    },
    {
      "id": "ActivityStreams::Activity.338782",
      "uuid": "2f64f786-6956-4ed6-a2b7-7e57611ed3b8",
      "type": "Create",
      "actor": {
        "id": "User.128526",
        "name": "Kristina",
        "type": "Person"
      },
      "object": {
        "name": "Job",
        "type": "wedo/Job",
        "id": "Transactable.38749",
        "url": "/jobs/38749"
      },
      "icon": "details",
      "content": "Kristina posted a new job. View job",
      "summary": "Seeker posted job",      
      "published": "2019-07-08T15:49:31+00:00",
      "read": false
    },
  ]
}
```

***


## Retrieve a Notification

### Arguments
| Name  | Description |
| --- | --- | 
| id | Unique id for the notification |

### Definition

**GET /api/v1/notifications/\<id\>**

### Example Request
`$ curl https://wedo.co.nz/api/v1/notifications/<id>`


### Example response

```
{
  "id": "ActivityStreams::Activity.338618",
  "uuid": "81ae2e7a-ff5a-4264-954b-31b79bba65ce",
  "type": "Remove",
  "actor": {
    "id": "User.128526",
    "name": "Kristina",
    "type": "Person"
  },
  "object": {
    "name": "Job",
    "type": "wedo/Job",
    "id": "Transactable.38634"
  },
  "icon": "withdraw",
  "content": "Kristina withdrew. Job is now closed",
  "summary": "Seeker withdrew job",
  "url": "/jobs/38634",
  "published": "2019-07-05T08:32:34+00:00",
  "read": false
}
```

***

## Mark as Read
Marks notification as read.

### Definition

**PUT /api/v1/notifications/\<id\>/mark-as-read**

### Example Request
`$ curl -X PUT https://wedo.co.nz/api/v1/notifications/\<id\>/mark-as-read`

### Example response
```
{
  "result": "true"  
}
```

***

## Mark All as Read
Marks notification as read.

### Definition

**PUT /api/v1/notifications/mark-as-read**

### Example Request
`$ curl -X PUT https://wedo.co.nz/api/v1/notifications/mark-as-read`

### Example response
```
{
  "result": "true"  
}
```

***

## Get unread count

### Definition

**GET /api/v1/notifications/unread-count**

### Example Request
`$ curl https://wedo.co.nz/api/v1/notifications/unread-count`

### Example response
```
{
  "result": 0  
}
```