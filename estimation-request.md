## Topics
* [Send estimation request](#send-estimation-request)

***

## Send estimation request
Sends request for estimation to `matched provider` for `job` described by their IDs

### Definition

**PUT /api/v1/jobs/\<jobid\>/estimation-request/\<providerid\>**

### Example Request
`$ curl -X PUT https://wedo.co.nz/api/v1/jobs/123/estimation-request/321

### Example response
```
{
  "result": true
}
```

***
