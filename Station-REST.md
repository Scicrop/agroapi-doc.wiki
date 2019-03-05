**API root address**: https://engine.scicrop.com/scicrop-engine-web/api/v1

**API status endpoint**: status/my/

Rest Description | Path | Method | JWT | HTTP Basic Auth
--- | --- | --- | --- | ---
List access to Stations | station/myAccess | GET | X | X
15 days forecast by `{stationId}` | station/forecast/15days/`{stationId}` | GET | X | X
Station latest reading by `{stationId}` | station/latestDataByStationId/`{stationId}` | GET | X | X
Station Daily Data (Post data example: `{"stationLst":[{"stationId":"999","stationDataLst":[{"date":"2017-01-31"}]}]}`) | station/getScicropStationDataByDayOnStationDataT | POST | X | X
Station Daily Cached Data (Post data example: `{"stationLst":[{"stationId":"999","stationDataLst":[{"date":"2017-01-24"},{"date":"2017-01-31"}]}]}`) | station/data/day | POST | X | X
Station Hourly Data (Post data example: `{"payloadEntity":{"stationLst":[{"stationId":"999","stationDataLst":[{"date":"2019-03-04 14:00:00"}, {"date":"2019-03-04 15:00:00"}, {"date":"2019-03-04 16:00:00"}, {"date":"2019-03-04 17:00:00"} ]}]}}`) | station/data/hour | POST (application/x-www-form-urlencoded) | X | X

### Result examples:
**station/data/hour**