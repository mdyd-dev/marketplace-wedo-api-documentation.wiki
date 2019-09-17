### Definition:

PATCH /api/job/decline-lead

### Request body:

| Field | Description |
| --- | --- |
| job_id | `String` id of the job |

```
curl -X PATCH -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NTU5NTV8MTU2OTg0MTQ2MQ==--93393a6dd22bc26a5edc5e83439833961aca0c62' -d '{"job_id": "1190"}' "https://wedo-qa.staging.oregon.platform-os.com/api/job/decline-lead"
```

### Response


| Field | Description |
| --- | --- |
| result -> model -> id | `String` id of the job|
| result -> model -> declined_at | `String` date of decline |

Example response:
```
  "errors":null,
  "result":{ 
    "model":{ 
      "job_id":"1190",
      "declined_at":"2019-09-17T10:20:40.000Z"
    }
  }
}
```

### Errors

```
{
  "errors":[{"message":"Unauthorized action with policy: quote_cancellable","locations":[{"line":3,"column":5}],"path":["form_submit"]}]
}
```
This happens when user tries to decline a job, that can't be declined (f.ex. already accepted a job).
```
