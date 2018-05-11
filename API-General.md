
- The base endpoint is: ```https://api.coinred.pro```

- All endpoints return a JSON object.

- All timestamp are in microseconds (0.000001 second).

- Any endpoint may return an error in the following format:

```
{
    "error": 30001,
    "error_msg": "optional human-readable error message"
}
```

- Error codes are listed below.

- For `POST` endpoints, parameters should be sent as a JSON object
  in the request body.