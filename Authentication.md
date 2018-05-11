
***


Each `POST` endpoint must be properly signed by an API key and secret.

- Include a ```timestamp``` parameter in the request, which is the current
  UNIX timestamp in microseconds. The server will only accept a request
  if its timestamp is in a small time window according to server time.
  Currently, the time window size is +/- 1 minute, which is subject to change.

- Send API key as HTTP header ```X-API-KEY```.

- Sign the request body by HMAC-SHA256 with the API secret as key,
  and send the signature hex digest as HTTP header ```X-API-SIGNATURE```.

Here is an example to query an order status:

- The API key:

```
API Key: 0123456789012345678901234567890123456789012345678901234567890123
API Secret: abcdefghijabcdefghijabcdefghijabcdefghijabcdefghijabcdefghijabcd
```

- The request body:

```
{"uuid":"12345678-abcd-1234-1234-12345678abcd","timestamp":151476480000000000}
```

- Sign the request with openssl:

```
[linux]$ echo -n '{"uuid":"12345678-abcd-1234-1234-12345678abcd","timestamp":151476480000000000}' | openssl dgst -sha256 -hmac "abcdefghijabcdefghijabcdefghijabcdefghijabcdefghijabcdefghijabcd"
(stdin)= 77ceb2ceb9d4dde8ea01b35df7c97efb602354dc590c2291fe8e2d853b64be43
```

- Send the request with curl:

```
[linux]$ curl -H "X-API-KEY: 0123456789012345678901234567890123456789012345678901234567890123" -H "X-API-SIGNATURE: 77ceb2ceb9d4dde8ea01b35df7c97efb602354dc590c2291fe8e2d853b64be43" -X POST 'https://api.coinred.pro/rest/v1/order_status' -d '{"uuid":"12345678-abcd-1234-1234-12345678abcd","timestamp":151476480000000000}'
```