1. The News REST offers lists of agricultural news published over the web and Twitter. These news are grouped in two sets:
    * Weather/Climate Agricultural News (news/byClimate)
    * Agricultural News by Crop (news/byCropType/{cropTypeId})
2. For both sets, the result will be inside a SciCropEntity object: `payloadEntity.newsEntityLst[].newsEntity`
    * Example of a Twitter news inside a newsEntity object:
```js
{
	"id": 1581,
	"refId": 341320,
	"urlStr": null,
	"text": "Combater praga de frutíferas com baixo custo - Agronegócio https://t.co/J8FkAYZGnh",
	"source": 2,
	"relevancyIndex": 1,
	"messageTs": 1509959403000
}
```

https://engine.scicrop.com/scicrop-engine-web/api/v1/news/byClimate
https://engine.scicrop.com/scicrop-engine-web/api/v1/news/byCropType/{cropTypeId}
https://engine.scicrop.com/scicrop-engine-web/api/v1/crop/getAll