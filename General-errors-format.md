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

