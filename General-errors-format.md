## General Error Format

When error occurs a json formatted message is send:

```
{
  "errors": [
    {
      "message": "Password Invalid email or password",
      "extensions": { "password": "Invalid email or password" }
    }
  ]
}
```

### `errors` schema:

| Field name  | Type | Description |
| --- | --- | --- |
| message | `string` | general error message |
| extensions  | array of objects  | when needed, provides detailed information about errors and related fields  |



