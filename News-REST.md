## Concepts:

1. The News REST,  [[once authorized by a JWT token|Basic-JWT-Authentication]], offers lists of agricultural news published over the web and Twitter. These news are grouped in two sets:

    * Weather/Climate Agricultural News (**news/byClimate**)
    * Agricultural News by Crop (**news/byCropType/{cropTypeId}**)

2. For both sets, the result will be inside a SciCropEntity object: `payloadEntity.newsEntityLst[].newsEntity`

    * Example of a Web and Twitter news inside a newsEntity[] object: 
```js
[
	{
		"id": 1596,
		"refId": 585750,
		"urlStr": "http://www.revistacampoenegocios.com.br/mecanizacao-no-plantio-de-mudas-a-inovacao-do-sistema/",
		"text": "Mecanização no plantio de mudas – A inovação do sistema",
		"source": 1,
		"relevancyIndex": 4,
		"messageTs": 1510142738000,
                "sourceTitle": "Revista Campo e Negócios"
	},
	{
		"id": 1581,
		"refId": 341320,
		"urlStr": null,
		"text": "Combater praga de frutíferas com baixo custo - Agronegócio https://t.co/J8FkAYZGnh",
		"source": 2,
		"relevancyIndex": 5,
		"messageTs": 1509959403000,
                "sourceTitle": "agrosoft"
	}
]
```

3. The property `newsEntity.source` means 1 = Web | 2 = Twitter
4. The property `newsEntity.relevancyIndex` indicates the level of importance of the news: 5 most relevant, 1 less relevant

## API Calls:

1. For Weather/Climate Agricultural News make a **GET** request (with a `content-type Header` with value `application/json`) in https://engine.scicrop.com/scicrop-engine-web/api/v1/news/byClimate

2. For Agricultural News by Crop make a **GET** request (with a `content-type Header` with value `application/json`) in https://engine.scicrop.com/scicrop-engine-web/api/v1/news/byCropType/{cropTypeId} .  

### How to get cropTypeIds:

1. To get access to **cropTypeIds** make a **GET** call (with a `content-type Header` with value `application/json`) in https://engine.scicrop.com/scicrop-engine-web/api/v1/crop/getAll also [[authorized by a JWT token|Basic-JWT-Authentication]]

2. In case of a **200 HTTP** status and a `responseEntity.returnId` equals zero the result will be like this:

```js
{
	"authEntity": {},
	"payloadEntity": {
		"cropEntityLst": [
			{
				"cropDescription": null,
				"cropStart": null,
				"cropPlanting": null,
				"cropHarvest": null,
				"cropTypeName": "ALGODÃO",
				"cropTypeSciName": "Gossypium hirsutum L. var. marie galante (Watt) Hutch",
				"cropTypeId": 5
			},
			{
				"cropDescription": null,
				"cropStart": null,
				"cropPlanting": null,
				"cropHarvest": null,
				"cropTypeName": "CAFÉ",
				"cropTypeSciName": "Coffea arabica L.",
				"cropTypeId": 2
			},
			{
				"cropDescription": null,
				"cropStart": null,
				"cropPlanting": null,
				"cropHarvest": null,
				"cropTypeName": "CANA",
				"cropTypeSciName": "Saccharum officinarum L.",
				"cropTypeId": 6
			},
			{
				"cropDescription": null,
				"cropStart": null,
				"cropPlanting": null,
				"cropHarvest": null,
				"cropTypeName": "HF",
				"cropTypeSciName": null,
				"cropTypeId": 7
			},
			{
				"cropDescription": null,
				"cropStart": null,
				"cropPlanting": null,
				"cropHarvest": null,
				"cropTypeName": "MILHO",
				"cropTypeSciName": "Zea mays L.",
				"cropTypeId": 1
			},
			{
				"cropDescription": null,
				"cropStart": null,
				"cropPlanting": null,
				"cropHarvest": null,
				"cropTypeName": "SOJA",
				"cropTypeSciName": "Glycine max (L.) Merr.",
				"cropTypeId": 4
			{
				"cropDescription": null,
				"cropStart": null,
				"cropPlanting": null,
				"cropHarvest": null,
				"cropTypeName": "TRIGO",
				"cropTypeSciName": "Triticum aestivum L.",
				"cropTypeId": 3
			}
		]

	},
	"actionEntityLst": [],
	"responseEntity": {
		"epochTime": 1515773965148,
		"returnId": 0,
		"returnMsg": "Success."
	}
}
``` 

3. The **cropTypeId** can be acessed by `payloadEntity.cropEntityLst[].cropEntity.cropTypeId`