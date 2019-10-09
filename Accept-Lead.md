### Definition:

PATCH /api/jobs/accept-lead/<job_id>

```
curl -X PATCH -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NTU5NTV8MTU2OTg0MTQ2MQ==--93393a6dd22bc26a5edc5e83439833961aca0c62'"https://wedo-qa.staging.oregon.platform-os.com/api/jobs/accept-lead/1188"
```

### Response


| Field | Description |
| --- | --- |
| result -> model -> id | `String` id of the job|
| result -> model -> accepted_at | `String` date of acceptance |

Example response:
```
  "errors":null,
  "result":{ 
    "model":{ 
      "job_id":"1188",
      "accepted_at":"2019-09-17T10:14:40.000Z"
    }
  }
}
```
