## Topics
* [Schema](#schema)
* [Upload a File](#create-a-file)
* [Retrieve a File](#retrieve-a-file)
* [Update a File](#update-a-file)
* ?Delete a File

***

## Schema
The schema defines all the fields that exist for a `file` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `string` | |
| ?name  | `string`  | |
| file_url  | `string`  | |
| file  | `File`  | |


***

## Upload a File

### Arguments
| Name  | Description |
| --- | --- | 
| file  | `File` |

Returns `file` object (with `id`, `file_url` and `name` (?) )

### Definition

**POST /api/v1/files**

### Example request

`$ curl -X POST https://wedo.co.nz/api/v1/files`

### Example response
```
{
  "id": 23,
  "file_url": "https://uploaded-file-url.pdf",
  "name": "uploaded-file-url.pdf"
}
```

***

## Retrieve a File

### Arguments
| Name  | Description |
| --- | --- | 
| id | Unique id for the file |

### Definition

**GET /api/v1/files/\<id\>**

### Example Request
`$ curl https://wedo.co.nz/api/v1/files/<id>`

### Example response
```
{
  "id": 23,
  "file_url": "https://uploaded-file-url.pdf",
  "name": "uploaded-file-url.pdf"
}
```

***

## Update a File

### Arguments
| Name  | Description |
| --- | --- | 
| id | Unique id for the file |
| file  | `File` to overwite existing file |

Returns `file` object (with `id`, `file_url` and `name` (?) )

### Definition

**PUT /api/v1/files/\<id\>**

### Example request

`$ curl -X PUT https://wedo.co.nz/api/v1/files/<id> -d '{"file":"File"}'`

### Example response
```
{
  "id": 23,
  "file_url": "https://uploaded-file-url.pdf",
  "name": "uploaded-file-url.pdf"
}
```

***