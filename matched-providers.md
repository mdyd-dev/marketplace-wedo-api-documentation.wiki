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
| location  | [`address`](/mdyd-dev/marketplace-wedo/wiki/address)  | _provide address type format_ |
| quote  | [`quote`](/mdyd-dev/marketplace-wedo/wiki/quote)  | _provide quote type format_ |
| isInterested  | `boolean`  | _describe when provider is interested (-> when buy a lead)_ |

***