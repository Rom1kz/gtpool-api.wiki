Firstly you need get API KEY from your gtpool.io account profile.

Request url format is [https://api.gtpool.io/v2/[REQUEST]?key=[YOUR_API_KEY]](https://api.gtpool.io/v2/%5BREQUEST%5D?key=%5BYOUR_API_KEY%5D). Use http POST request with JSON body.

Each request has it's own request URI and some of requests required JSON-formed POST body

Response JSON format

```
{
  "result": true,
  "payload": {
     [JSON_OBJECT]
  }
}
```
HTTP 200 OK will returns on success requests

When the request fails you will get
```
{
  "result": false
}
```
To understand what's wrong you have to check HTTP result code
```
400 BadRequest - data you sent is not valid
401 Unauthorized - check API key
404 NotFound - requested resource not found
500 InternalError - smth wrong, contact me when you get it ))
509 LimitExceeded - some requests has limits and you reached one
```


Note: Make sure you are using valid UserAgent header in the requests. Otherwise you may get error 403 from CloudFlare.