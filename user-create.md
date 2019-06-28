## Create new user

### Arguments
| Name  | Description |
| --- | --- | 
| first_name  | |
| email  | |
| password | at least 8 characters |
| mobile_number | NZ correct phone number, for example `+6480012345678` | 
| accept_tos | `boolean`, has to be true to create user | 

### Definition

**POST /api/v1/user/create**

### Example request

`$ curl -X POST https://wedo.co.nz/api/v1/user/create`

### Example response

```
{
  "user_id": "6",
  "token": "NnwxNTYyODQ2NjQy--f89a68400148eaa570046fc3f134fbc08c7a0865"
}
```

***