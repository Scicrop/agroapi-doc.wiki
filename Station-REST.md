**API root address**: https://engine.scicrop.com/scicrop-engine-web/api/v1

**API status endpoint**: status/my/

Rest Description | Path | Method | JWT | HTTP Basic Auth
--- | --- | --- | --- | ---
List access to Stations | station/myAccess | GET | X | X
15 days forecast by `{stationId}` | station/forecast/15days/`{stationId}` | GET | X | X
Station latest reading by `{stationId}` | station/latestDataByStationId/`{stationId}` | GET | X | X
Station Daily Data (Post data example: `{"payloadEntity": {"stationLst":[{"stationId":"999","stationDataLst":[{"date":"2017-01-31"}]}]} }`) | station/getScicropStationDataByDayOnStationDataT | POST (application/json) | X | X
Station Daily Cached Data (Post data example: `{"payloadEntity":{"stationLst":[{"stationId":"999","stationDataLst":[{"date":"2018-01-24"}, {"date":"2018-01-31"} ]}]}}`) | station/data/day | POST (application/x-www-form-urlencoded) | X | X
Station Hourly Data (Post data example: `{"payloadEntity":{"stationLst":[{"stationId":"999","stationDataLst":[{"date":"2019-03-04 14:00:00"}, {"date":"2019-03-04 15:00:00"}, {"date":"2019-03-04 16:00:00"}, {"date":"2019-03-04 17:00:00"} ]}]}}`) | station/data/hour | POST (application/x-www-form-urlencoded) | X | X

### Result examples:
**station/data/hour**
- atPression: (inches/hg)
- date: (epoch UTC)
- prec: (inches)
- humidity: (percentage)
- windDir: (degrees)
- max_temperature: (fahrenheit)
- min_temperature: (fahrenheit)
- avg_temperature: (fahrenheit)
- windSpeed: (miles/h)
- windGust: (miles/h)
- radiation: (W/m²)
- uvIdx: (integer, UV index)
- readings: (total number of readings from station in the search range)
