# Basic info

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


**Note:** Make sure you are using valid UserAgent header in the requests. Otherwise you may get error 403 from CloudFlare.

**Note:** All the balances and rewards fields represented in satoshi format as long value, to convert it to human-readable format you must divide long value to 100000000

**Note:** All the time fields represented as unix timestamp integer value, use converters to get human-readable format

# Methods

## Account Summary
```
https://api.gtpool.io/v2/account/summary?key=[YOUR_API_KEY]
```

Response:
```
{
	"result": true,
	"payload": [
	[...]
		{
		"balance": 1052852271,
		"coin": "PWR",
		"coinPriceBtc": 4,
		"coinPriceUsd": 0.0032011,
		"immature": 0,
		"luck": 84.7,
		"reward": 1052852271,
		"reward24h": 1052852271
		}
	[...]
	]
}
```

Description:
```
coin		- coin ticker
balance		- current balance value
coinPriceUsd	- coin price in USD as double value
coinPriceBtc	- coin price in bitcoin satoshi
immature	- value of not matured coins
luck		- account personal coin luck
reward		- your coin reward on the pool for all the time
reward24h	- your coin reward for the last 24h period
```

## Account Chart
```
https://api.gtpool.io/v2/account/chart?key=[YOUR_API_KEY]
```

To represent last 24h of mining as chart or smth else you can request this method
