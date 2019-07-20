## Topics
* [Change password](#change-password)

***

### Arguments
| Name  | Description |
| --- | --- | 
| password | `string` min length 8 characters |

## Change password
Change password of current user. Please note it invalidates any existing tokens.

### Definition

**PUT api/user/change-password**

### Example Request
`$ curl -X PUT -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NnwxNTY0ODMxNDc3--f15b6d3a1c069ccf537b4200162d947714ab5d4d' -d '{"password": "my-new-password"}' "https://wedo.co.nz/api/user/change-password"`

### Example response
```
{
  "errors":null,
  "result":{
    "user":{
      "id":"6",
      "token":"NnwxNTY0ODQzMzU5--4b36b447b1b8450dc26148c5eb4e151475edc335"
    }
  }
}
```
***


