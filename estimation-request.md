## Topics
* [Send estimation request](#send-estimation-request)

***

## Send estimation request
Sends request for estimation to `matched provider` for `job` described by their IDs

### Definition

**POST /api/jobs/estimation-request/\<job_id\>**

### Example Request
`$ curl -X POST https://wedo.co.nz/api/jobs/estimation-request/123 -d '{"provider_id": "321"}'`

### Example response
```
{
  "result": true
}
```

***
