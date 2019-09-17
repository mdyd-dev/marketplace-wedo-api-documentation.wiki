## Accept lead
### Definition:

PATCH /api/job/accept-lead

### Request body:

| Field | Description |
| --- | --- |
| job_id | `String` id of the job |

```
curl -X PATCH -H 'Accept: application/json' -H 'Content-Type: application/json' -H 'UserTemporaryToken: NTU5NTV8MTU2OTg0MTQ2MQ==--93393a6dd22bc26a5edc5e83439833961aca0c62' -d '{"job_id": "1187"}' "https://wedo-qa.staging.oregon.platform-os.com/api/job/accept-lead"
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

### Errors

```
  {
    "errors":[{"message":"Provider doesn't have stripe payments enabled"}],
    "result":null
  }
```
This happens when a provider tries to accept the lead of the job, that has promo code associated with it, and the provider doesn't have stripe payments enabled.

```
  {
    "errors":[{"message":"Expired promo code for the job"}],
    "result":null
  }
```
This happens when a provider has stripe payments enabled, but the job has promo code associated with it, and promo code is expired.

```
{
  "errors":[{"message":"Unauthorized action with policy: quote_acceptable","locations":[{"line":3,"column":5}],"path":["form_submit"]}]
}
```
This happens when user tries to accept a job, that can't be accepted (f.ex. already declined job).
```
{
  "errors":[{"message":"Unauthorized action with policy: check_available_credits_balance","locations":[{"line":3,"column":5}],"path":["form_submit"]}]
}
```
This happens when user tries to accept a job and doesn't have enough balance / free leads.