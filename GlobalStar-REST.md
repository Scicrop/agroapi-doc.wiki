**API root address**: https://engine.scicrop.com/scicrop-engine-web/api/v1

**Endpoint to get Smartone C coordinates by ESN and Date range**: globalstar/getByEsnDate/{esn}?init=yyyy-mm-dd&end=yyyy-mm-dd

**Example**: ```$ curl -X GET -H 'Accept: application/json' --user email:password "https://engine.scicrop.com/scicrop-engine-web/api/v1/globalstar/getByEsnDate/X-XXXXXXX?init=yyyy-mm-dd&end=yyyy-mm-dd"``` 

**Endpoint to get last Smartone C coordinates by ESN**: globalstar/getLastLocByEsn/{esn}

**Example**: ```$ curl -X GET -H 'Accept: application/json' --user email:password "https://engine.scicrop.com/scicrop-engine-web/api/v1/globalstar/getByEsnDate/X-XXXXXXX?init=yyyy-mm-dd&end=yyyy-mm-dd"``` 
