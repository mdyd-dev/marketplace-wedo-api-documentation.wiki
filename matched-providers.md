## Topics
* [Schema](#schema)
* [List matched providers](#list-matched-providers)

***
## Schema
The schema defines all the fields that exist for a `matched-provider` object.

| Field name  | Type | Description |
| --- | --- | --- |
| id | `string` | |
| avatar_url  | `string`  | |
| business_name  | `string`  | |
| location  | [`address`](/mdyd-dev/marketplace-wedo/wiki/address)  | address object |
| quote  | [`quote`](/mdyd-dev/marketplace-wedo/wiki/quote)  | quote object |
| isInterested  | `boolean`  | _describe when provider is interested (-> when buy a lead)_ |

***