# Intro

**API v2 is still under development, feel free to propose any features and ideas**



***

Firstly you need get API KEY from your gtpool.io account profile.

Request url format is [https://api.gtpool.io/v2/[REQUEST_URI]?key=[YOUR_API_KEY]](https://api.gtpool.io/v2/%5BREQUEST%5D?key=%5BYOUR_API_KEY%5D). 

Each request has it's own URI and some of requests requires JSON-formed body

Response JSON format

```
{
  "result": true,
  "payload": [
     [JSON_OBJECT]
  ]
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
400 BadRequest			- data you sent is not valid
401 Unauthorized		- check API key
402 PaymentRequired		- in most cases it means insufficient funds
403 Forbidden			- API key has no permission for requested method
404 NotFound			- requested resource not found
422 Unprocessable		- data you sent is out of allowed range
500 InternalError		- smth wrong, contact me when you get it ))
509 LimitExceeded		- some requests has limits and you reached one
540 TemporarilyDisabled		- request you made can't be processed at present
```


**Note:** Make sure you are using valid UserAgent header in the requests. Otherwise you may get error 403 from CloudFlare.

**Note:** All the balances and rewards fields represented as satoshi format as long value, to convert it to human-readable format you have to divide long value to 100000000

**Note:** All the time fields represented as unix timestamp integer value, use converters to get human-readable format

# Methods

## Account Summary
```
POST https://api.gtpool.io/v2/account/summary?key=[YOUR_API_KEY]
```

Response:
```
{
	"result": true,
	"payload": [
	[...]
		{
		"coin": {
			"ticker": "PWR",
			"picture": "https://static.gtpool.io/img/coin/pwr.png",
			"priceBtc": 4,
			"priceUsd": 0.0032011
		},
		"balance": 1052852271,
		"immature": 0,
		"reward": 1052852271,
		"reward24h": 1052852271
		"workersOnline": 1,
		"workersOffline": 0,
		"hashrate": 4176705882,
		"luck": 84.7
		}
	[...]
	]
}
```

Description:
```
coin.ticker	- coin ticker
coin.picture	- coin logo
coin.priceUsd	- coin price in USD as double value
coin.priceBtc	- coin price in bitcoin satoshi

balance		- current balance value
immature	- value of not matured coins
reward		- your coin reward on the pool for all the time
reward24h	- your coin reward for the last 24h period
workersOnline	- online workers count
workersOffline	- offline workers count
hashrate	- sum of workers hashrate
luck		- account personal coin luck
```
## Account Overall Report
```
POST https://api.gtpool.io/v2/account/overall?key=[YOUR_API_KEY]
```
This request returns 30 days summarized mining overall report

Response:
```
{
	"result": true,
	"payload": [
	[...]
	{
		"date": 1732492800,
		"hashrate": 4322087009,
		"workers": 1
		"minings": [
		[...]
		{
			"mining": "ZIL / 10 G / PPLNS",
			"coin": "ZIL",
			"difficulty": 621458829074771,
			"reward": 2034800482,
			"priceBtc": 529,
			"priceBtcOndate": 509,
			"priceUsd": 0.5017,
			"priceUsdOndate": 0.4967,
			"sharesInvalid": 0,
			"sharesStale": 1,
			"sharesValid": 948,
			"workers": 1
		}
		[...]
		]
	}
	[...]
	]
}
```
Description:
```
date			- unix timestamp frame corresponding to a single day
hashrate		- average daily hashrate
workers			- workers count that sent at least 1 valid share this day
minings			- detailed mining sections
minings.mining		- pool mining configuration
minings.coin		- a coin configured in this mining
minings.difficulty	- average mining network difficulty
minings.reward		- reward obtained on this day
minings.priceUsd	- reward represented as USD (actual costs)
minings.priceBtc	- reward represented as BTC in sat (actual costs)
minings.priceUsdOndate	- reward represented as USD (on date costs)
minings.priceBtcOndate	- reward represented as BTC in sat (on date costs)
minings.sharesValid	- valid shares count
minings.sharesStale	- stale shares count
minings.sharesInvalid	- invalid shares count
minings.workers		- workers count that sent at least 1 valid share
```


## Account Chart
```
POST https://api.gtpool.io/v2/account/chart?key=[YOUR_API_KEY]
```

To represent last 24h of mining as chart or smth else you can request this method

Response will contain 144 data objects with 10 min frame each

Response:
```
{
	"result": true,
	"payload": [
	[...]
		{
		"time": 1711383000,
		"b": 0,
		"hr": 4724470588,
		"i": 0,
		"s": 0,
		"v": 278,
		"wc": 1
		}
	[...]
	]
}
```

Description:
```
time		- unix timestamp frame
b		- blocks
hr		- hashrate
v		- valid shares
s		- stale shares
i		- invalid shares
wc		- workers count with atleast one valid share
```

## Coin List
```
POST https://api.gtpool.io/v2/coin/list?key=[YOUR_API_KEY]
```
This request will return all the coin available on the pool

Response:
```
{
	"result": true,
	"payload": [
	[...]
	{
            "ticker": "ETC",
            "name": "Ethereum Classic",
            "status": true,
            "picture": "https://static.gtpool.io/img/coin/etc.png",
            "site": "https://ethereumclassic.org/",
            "priceBtc": 45826,
            "priceUsd": 31.9200000762939,
            "minPayout": 10000000,
            "chain": {
                "blockReward": 256000000,
                "blockTime": 14.85,
                "difficulty": 2174059803460857,
                "hashrate": 146401329805601,
                "height": 19576847
            },
            "pool": {
                "lastBlockFound": 19576616,
                "lastBlockTime": 1711469436,
                "workersCount": 1274,
                "workersHashrate": 1556267904104
            },
            "profit": {
                "forecast": 9461613,
                "hashrate": 1000000000,
                "interval": 86400
            }
        }
	[...]
]}
```

Description:
```
ticker			- coin unique ticker
name			- name of the project
status			- status of the chain, it may go down on network failures
picture			- project logo
site			- project official site
priceBtc		- bitcoin satoshi value
priceUsd		- USD price as double
minPayout		- minimal payout available

chain.blockReward	- base reward miner will get for each block found
chain.blockTime		- chain block time for the last 100 blocks
chain.difficulty	- current network difficulty
chain.hashrate		- current network hashrate
chain.height		- the last block found in the chain

pool.lastBlockFound	- last block found by the pool
pool.lastBlockTime	- unix timestamp when last block has been found
pool.workersCount	- pool workers
pool.workersHashrate	- pool hashrate

profit.hashrate		- hashrate used to calculate forecast
profit.interval		- time frame in seconds used to calculate forecast
profit.forecast		- calculated reward
```

## Worker Summary
```
POST https://api.gtpool.io/v2/worker/summary?key=[YOUR_API_KEY]
```

This request will return summarized workers info

Response:
```
{
	"result": true,
	"payload": {
		"online": 181,
		"offline": 82,
		"hashrate": 36734470497,
		"hashrateAvg": 38202161861,
		"logins24h": 73,
        	"shares": {
            		"valid1h": 13371,
            		"stale1h": 40,
            		"invalid1h": 1
        	}
	}
}
```

Description:
```
online			- count of online workers
offline			- count of offline workers
hashrate		- hashrate sum
hashrateAvg		- average hashrate sum
logins24h		- sum of all workers longins for the past 24h

shares.valid1h		- sum of valid shares for the last 1h period
shares.stale1h		- sum of stale shares for the last 1h period
shares.invalid1h	- sum of invalid shares for the last 1h period
```

## Worker List
```
POST https://api.gtpool.io/v2/worker/list?key=[YOUR_API_KEY]
```

This request will return all the account workers, created on the pool

Response:
```
{
	"result": true,
	"payload": [
	[...]
		{
		"uniq": "WXmqmWmh5P4Y1R7UdTLUmTv",
		"status": true,
		"name": "forest",
		"description": "forest",
		"created": 1701973851,
		"updated": 1711474221,
		"coin": {
			"ticker": "OCTA",
			"picture": "https://static.gtpool.io/img/coin/octa.png"
		},
		"mining": {
			"uniq": "MD85QXooHsvBXtb4w5GYR1n",
			"config": "OCTA / 10 G / PPLNS"
		},
		"shares": {
			"invalid1h": 0,
			"lastValid": 1711474298,
			"stale1h": 11,
			"valid1h": 1468
		},
		"hashrate": 4210941176,
		"hashrateAvg": 4086362744,
		"lastLogin": 1711417685,
		"logins24h": 9
		}
	[...]
	]
}
```


Description:
```
uniq			- unique worker ID you must use in worker-specific requests
status			- worker status, `true` when last share received in the last 20 min period, `false` otherwise
name			- unique name of the worker
description		- description you can fill through the pool form
created			- time the worker created
update			- time the worker updated

coin.ticker		- the coin the worker is mining
coin.picture		- coin logo

mining.uniq		- mining unique identificator you must use in mining-specific requests
mining.config		- mining configuration

shares.valid1h		- valid shares for the last 1h period
shares.stale1h		- stale shares for the last 1h period
shares.invalid1h	- invalid shares for the last 1h period
shares.lastValid	- last valid share unix timestamp

hashrate		- worker current hashrate
hashrateAvg		- worker averaga hashrate for the last 24h period
lastLogin		- last login unix timestamp
logins24h		- workers logins for the last 24h period
```

## Mining List
```
POST https://api.gtpool.io/v2/mining/list?key=[YOUR_API_KEY]
```

This request will return all the mining configs available on the pool

Response:
```
{
	"result": true,
	"payload": [
	[...]
		{
		"coin": {
			"ticker": "ETC" 
			"picture": "https://static.gtpool.io/img/coin/etc.png"
		},
		"uniq": "M8aMJ3QwZqUnofqvzKVGhb5",
		"config": "ETC / 10 G / PPLNS"
		}
	[...]
	]
}
```

Description:
```
coin.ticker	- the coin the worker is mining
coin.picture	- coin logo

uniq		- unique mining ID you must use in mining-specific requests
config		- mining configuration
```

## Mining Change
```
POST https://api.gtpool.io/v2/mining/change?key=[YOUR_API_KEY]
```

This request will change the workers mining config.

JSON-formed POST body with mining and workers info required.

Request:
```
{
	"mining": "MD85QXooHsvBXtb4w5GYR1n", 
	"workers": ["WXmqmWmh5P4Y1R7UdTLUmTv"]
}
```

Description:
```
mining		- unique mining ID
workers		- array of workers uniq the mining will changed for
```

Response:
```
{
	"result": true
}
```

## Round List
```
POST https://api.gtpool.io/v2/round/list?key=[YOUR_API_KEY]
```
This request will return last rounds entries

Response:
```
{
	"result": true,
	"payload": [
	[...]
		{
		"coin": {
			"ticker": "OCTA",
			"picture": "https://static.gtpool.io/img/coin/octa.png"
		},
		"mining": {
			"uniq": "MD85QXooHsvBXtb4w5GYR1n",
			"config": "OCTA / 10 G / PPLNS"
		},
		"number": 2403261850,
		"total": 3450007706,
		"shares": 1486,
		"weight": 0.00261538678156064,
		"reward": 8932874,
		"fee": 90231,
		"source": "Mining",
		"status": "Distributed",
		"created": 1711469522
		}
	[...]
	]
}
```

Description:
```
coin.ticker	- the coin the worker is mining
coin.picture	- coin logo

mining.uniq	- mining unique identificator you must use in mining-specific requests
mining.config	- mining configuration

number		- coin round unique number
total		- total round reward
shares		- your shares in the round
weight		- your weight based on your shares
reward		- your reward base on the weight
fee		- pool fee
source		- source of reward
status		- round status [Created, Distributed, Committed, Rejected]
created		- unix timestamp the round was created
```

## Balance List
```
POST https://api.gtpool.io/v2/balance/list?key=[YOUR_API_KEY]
```
This request will return coins balances available for payouts


Response:
```
{
	"result": true,
	"payload": [
	[...]
		{
		"coin": {
			"ticker": "PWR",
			"picture": "https://static.gtpool.io/img/coin/pwr.png",
			"priceBtc": 4,
			"priceUsd": 0.0032011
		},
		"balance": 1052852271
		}
	[...]
	]
}
```

Description:
```
coin.ticker	- coin ticker
coin.picture	- coin logo
coin.priceUsd	- coin price in USD as double value
coin.priceBtc	- coin price in bitcoin satoshi

balance		- coin balance
```

## Balance Entry List
```
POST https://api.gtpool.io/v2/balance/entry/list?key=[YOUR_API_KEY]
```
This request will return last coins balance entries

Every matured round or payout changes the balance, so you can get the list of balance changes

Response:
```
{
	"result": true,
	"payload": [
	[...]
		{
		"coin": {
			"ticker": "PWR",
			"picture": "https://static.gtpool.io/img/coin/pwr.png"
		},
		"before": 986553502,
		"amount": 66298769,
		"after": 1052852271,
		"description": "Confirmed Round 2403260350",
		"created": 1711416723
		}
	[...]
	]
}
```

Description:
```
coin.ticker	- coin ticker
coin.picture	- coin logo

before		- balance value before change
amount		- sum of change
after		- balance value after change
description	- the reason of balance change
created		- unix timestamp the record created
```

## Payout List
```
POST https://api.gtpool.io/v2/payout/list?key=[YOUR_API_KEY]
```

This request will return list of the last payouts

Response:
```
{
	"result": true,
	"payload": [
	[...]
        {
            "coin": {
                "picture": "https://static.gtpool.io/img/coin/octa.png",
                "ticker": "OCTA"
            },
            "wallet": {
                "uniq": "T3YfjKg7c5FARSsMvujGXXX",
                "hash": "0x...",
                "description": "octa"
            },
            "amount": 100000000,
            "status": "Completed",
            "txHash": "0x...",
            "txLink": "https://explorer.octa.space/tx/0x...",
            "type": "Withdrawal",
            "uniq": "P7oUjDPu3DdDckwUMWdzXXX",
            "created": 1712097050
        }
	[...]
	]
}
```

Description:
```
coin.ticker		- coin ticker
coin.picture		- coin logo

wallet.uniq		- unique ID of the wallet
wallet.hash		- blockchain wallet hash
wallet.description	- user filled wallet description

amount			- payout amount in satoshi
status			- payout status [Created, Pending, Completed, Failed, Denied, Reverted]
txHash			- blockchain tx hash
txLink			- explorer link
type			- payout type [Withdrawal, Automatic]
uniq			- unique payout ID
created			- unix timestamp payout was created
```

## Payout Wallet List
```
POST https://api.gtpool.io/v2/payout/wallet/list?key=[YOUR_API_KEY]
```

This request will return list of account wallets

Response:
```
{
	"result": true,
	"payload": [
	[...]
        {
            "coin": {
                "picture": "https://static.gtpool.io/img/coin/octa.png",
                "ticker": "OCTA"
            },
            "uniq": "T3YfjKg7c5FARSsMvujGXXX",
            "hash": "0x...",
            "description": "octa",
            "amountMin": 100000000,
            "amountMax": 300000000000,
            "automatic": false,
            "threshold": 100000000,
            "created": 1712095888
        }
	[...]
	]
}
```

Description:
```
coin.ticker	- coin ticker
coin.picture	- coin logo

uniq		- unique ID of the wallet
hash		- blockchain wallet hash
description	- user filled wallet description
amountMin	- minimum allowed amount
amountMax	- maximum allowed amount
automatic	- is automatic payouts enable for this wallet
threshold	- automatic payout amount threshold
created		- unix timestamp wallet was created
```


## Payout Create
```
POST https://api.gtpool.io/v2/payout/create?key=[YOUR_API_KEY]
```

This request will produce a payout

Request:
```
{
	"wallet": "T3YfjKg7c5FARSsMvujGXXX", 
	"amount": 100000000
}
```

Description:
```
wallet		- unique wallet ID
amount		- payout amount in satoshi
```

Response:
```
{
	"result": true,
	"payload": {
            "coin": {
                "picture": "https://static.gtpool.io/img/coin/octa.png",
                "ticker": "OCTA"
            },
            "wallet": {
                "uniq": "T3YfjKg7c5FARSsMvujGXXX",
                "hash": "0x...",
                "description": "octa"
            },
            "amount": 100000000,
            "status": "Created",
            "txHash": "0x...",
            "txLink": "https://explorer.octa.space/tx/0x...",
            "type": "Withdrawal",
            "uniq": "P7oUjDPu3DdDckwUMWdzXXX",
            "created": 1712097050
        }
}
```

Description:
```
coin.ticker		- coin ticker
coin.picture		- coin logo

wallet.uniq		- unique ID of the wallet
wallet.hash		- blockchain wallet hash
wallet.description	- user filled wallet description

amount			- payout amount in satoshi
status			- payout status [Created, Pending, Completed, Failed, Denied, Reverted]
txHash			- blockchain tx hash
txLink			- explorer link
type			- payout type [Withdrawal, Automatic]
uniq			- unique payout ID
created			- unix timestamp payout was created
```

Payout may fail with one of the error code below
```
402 PaymentRequired		- insufficient funds
403 Forbidden			- API key has no permission for payouts requests
422 Unprocessable		- data you sent is out of allowed range (out of min and max amount)
540 TemporarilyDisabled		- payouts for the coin you requested is temporarily disabled
```