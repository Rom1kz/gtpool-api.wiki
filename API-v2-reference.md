Firstly you need get API KEY from your gtpool.io account profile.

Request url format is [https://api.gtpool.io/v2/[REQUEST]?key=[YOUR_API_KEY]](https://api.gtpool.io/v2/%5BREQUEST%5D?key=%5BYOUR_API_KEY%5D). Use http POST request with JSON body.

Each request has it's own request URI and some of requests required JSON-formed POST body


Note: Make sure you are using valid UserAgent header in the requests. Otherwise you may get error 403 from CloudFlare.