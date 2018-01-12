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
		"messageTs": 1510142738000
	},
	{
		"id": 1581,
		"refId": 341320,
		"urlStr": null,
		"text": "Combater praga de frutíferas com baixo custo - Agronegócio https://t.co/J8FkAYZGnh",
		"source": 2,
		"relevancyIndex": 5,
		"messageTs": 1509959403000
	}
]
```

3. The property `newsEntity.source` means 1 = Web | 2 = Twitter
4. The property `newsEntity.relevancyIndex` indicates the level of importance of the news: 5 most relevant, 1 less relevant

## API Calls:

1. For Weather/Climate Agricultural News make a **GET** request in https://engine.scicrop.com/scicrop-engine-web/api/v1/news/byClimate

2. For Agricultural News by Crop make a **GET** request in https://engine.scicrop.com/scicrop-engine-web/api/v1/news/byCropType/{cropTypeId} . However you will need to know the cropTypeId, in order to get news of a specific crop. To get access to cropTypeIds make a **GET** call in https://engine.scicrop.com/scicrop-engine-web/api/v1/crop/getAll