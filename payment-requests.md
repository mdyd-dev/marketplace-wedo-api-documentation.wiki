## Topics
* [Schema](#schema)
* [Get payment requests list](#get-payment-requests-list)
* [Add payment request](#set-payment-request) (providers only)
* [Pay payment request](#pay-payment-request) (seekers only)

***
## Schema
The schema defines all the fields that exist for a `payment-request` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `integer` |  |
| amount | `integer`  | in cents |
| comment | `text`  | |
| created_at | `datetime` |  |
| type | `string` | `onplatform` \| `offplatform` |
| job_id | `string` \| `null` |  |
| mobile_number | `string` \| `null` | NZ mobile number. |
| payer_first_name | `string` \| `null` |  |
| invoice_number | `string` \| `null` | |
| attachment_url | `string` \| `null` | |

***

## Get payment requests list
Get list of payment requests done by current user (provider).

### Arguments
| Name  | Description |
| --- | --- | 
| page | Current page of the collection. Default: `1` |
| per_page | Maximum number of items to be returned in result set. Default: `20` |
| order | Order sort attribute ascending or descending. `desc` or `asc`. Default: `desc` |
| orderby | Sort collection by object attribute. Default: `created_at`. One of: _provide proper fields_ |

### Definition

**GET /api/v1/payment-requests**

### Example Request
`$ curl https://wedo.co.nz/api/v1/payment-requests`


### Example response

```
{
  "total_items_count": 23,
  "items": [
    {
      "id": "6",
      "amount": 10000,
      ...
      "attachment_url": "https://some-attachment-url.pdf"
    },
    {
      "id": "9",
      "amount": 5000,
      ...
      "attachment_url": null
    }
  ]
}
```
***

## Add payment request
If user is provider:
Add and sent payment request to user (seeker).

### Arguments
| Name  | Description |
| --- | --- | 
| amount | in cents |
| job_id | Mandatory for `onplatform` type |
| mobile_number | Mandatory for `offplatform` type |
| type | default: `onplatform`  |
| comment | text |
| attachement_url |  |


### Definition

**POST /api/v1/payment-requests**

### Example Request
`$ curl -X POST https://wedo.co.nz/api/v1/payment-requests`

### Example response
```
{
  "payment_id": "6"  
}
```

***

## Pay payment request
If user is seeker:
Pays payment request of user (provider).

### Arguments
| Name  | Description |
| --- | --- | 
| amount | in cents |
| promo_code | only for `onplatform` payments |

### Definition

**PUT /api/v1/payment-requests**

### Example Request
`$ curl -X PUT https://wedo.co.nz/api/v1/payment-requests/<id> -d '{"amount":1200}'`

### Example response
```
{
  "result": true  
}
```
***