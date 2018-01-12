## JWT Token generation:

1. Make a POST request to https://engine.scicrop.com/scicrop-engine-web/api/v1/userauth/token
    * This request must contain an `Authorization header`, and its value must be `Basic <base64 encoded user:password>`
    * This request must contain an application/json raw body with the following SciCropEntity object: `{"authEntity":{"userEntity":{"email":"YOURAPIREGISTEREDEMAIL"}}}`

2. The result will be a SciCropEntity object like this: 
```js
{
	"authEntity": {
		"totp": null,
		"userEntity": {
			"serviceName": null,
			"userEntityId": YOURID,
			"email": "YOURAPIREGISTEREDEMAIL",
			"seedB64": null,
			"publicKey": null,
			"hash": null,
			"rhash": null,
			"timeC": null,
			"timeU": null,
			"api_id": null,
			"terms": null,
			"status": -1,
			"lang": null
		},
		"jSessionId": "YOURTOKENSESSIONID",
		"referrer": null,
		"user_agent": null,
		"client_ip": null,
		"jwtToken": "eyJraWQiOiMzBnZlIxZnVsdDJyUGU1UDNhN1YzI0dlVCcVFBNGtJMVlyQzU4dlJXIiwidHlwIjoiSldUIiwiYWxnIjoifQ.eyJpc3MiOiJodHRwczovL2VMvqHmqKRB0zuZ2luZS5zY2ljcm9wLmNvbSJ9.XfMER8bVBc9lnhh9uDzCs9fiSFMyNTYI6Ihz8a0Y"
	},
	"payloadEntity": null,
	"actionEntityLst": null,
	"responseEntity": {
		"epochTime": 1520572011576,
		"returnId": 0,
		"returnMsg": "Success."
	}
}
```

3. After get a **200 HTTP** status, check the if `responseEntity.returnId` is equal zero, it will confirm a valid response. Then get the content of `authEntity.jwtToken`, it will be necessary for your next API calls.

## API calls with JWT token:

1. In order to test if your authorization token is working, make a GET request to this url https://engine.scicrop.com//scicrop-engine-web/api/v1/status/token
    * Add to your request an `Authorization method` with value `Bearer YOURJWTTOKEN`