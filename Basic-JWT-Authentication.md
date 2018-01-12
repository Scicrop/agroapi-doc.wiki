## JWT Token generation:

> To learn about JWT concepts, go to: https://jwt.io/

1. Make a **POST** request to https://engine.scicrop.com/scicrop-engine-web/api/v1/userauth/token
    * This request must contain an `Authorization header`, and its value must be `Basic <base64 encoded user:password>`
    * This request must contain a `content-type Header` with value `application/json`
    * This request must contain an **application/json** raw body with the following SciCropEntity object: `{"authEntity":{"userEntity":{"email":"YOURAPIREGISTEREDEMAIL"}}}`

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
			"publicKey": null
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

4. Each token will receive an expiration time based on the REST/Service consumed.

## API calls with JWT token:

1. In order to test if your authorization token is working, make a **GET** request to this url https://engine.scicrop.com/scicrop-engine-web/api/v1/status/token
    * Add to your request an `Authorization Header` with value `Bearer YOURJWTTOKEN`
    * This request must contain a `content-type Header` with value `application/json` 

2. The result, in case of a **200 HTTP** status and a `responseEntity.returnId` equals zero, will be a SciCropEntity object like that:

```js
{
	"authEntity": {},
	"payloadEntity": {
		"restLst": [
			{
				"restName": "/userauth/token",
				"restDesc": "Get bearer token",
				"restApiLevel": 0,
				"restMethod": "POST"
			}
		],
		"userAuthLst": [
			{
				"userEntityId": USERUSERENTITYID,
				"email": "YOURAPIREGISTEREDEMAIL",
				"seedB64": null,
				"publicKey": null,
				"timeC": 1484050055606,
			}
		],
		"personEntityLst": [
			{
				"name": "YOURFULLNAME",
				"phone": "555-555-555",
				"locationEntity": {
					"address": {
						"countryName": "BRASIL",
						"provinceName": "SÃO PAULO",
						"name": "São Paulo",
						"address": "----",
						"zipCode": "----",
					},
				},
				"saasPlanEntity": {
					"name": "free.package",
					"farms_number": 1,
					"groupId": 3,

				},
				"id": YOURPERSONID,
			}
		]
	},
	"actionEntityLst": [],
	"responseEntity": {
		"epochTime": 1515018557676,
		"returnId": 0,
		"returnMsg": "Success."
	}
}
``` 

3. In the above result, give special attention to `payloadEntity.restLst` where you can see the RESTs you have access.