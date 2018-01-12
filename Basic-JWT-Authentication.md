1. Make a POST request to https://engine.scicrop.com/scicrop-engine-web/api/v1/userauth/token
    * This request must contain an Authorization header, and its value must be Basic <base64 user:password>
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
			"tipo": -1,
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
		"id": -1,
		"epochTime": 1515762057201,
		"returnId": 0,
		"returnMsg": "Success."
	}
}
```