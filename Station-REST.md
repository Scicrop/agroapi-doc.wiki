API root address: https://engine.scicrop.com/scicrop-engine-web/api/v1

API status endpoint: status/my/

Rest Description | Path | Method | JWT | HTTP Basic Auth
--- | --- | --- | --- | ---
List access to Stations | station/myAccess | GET | X | X
15 days forecast by `{stationId}` | station/forecast/15days/`{stationId}` | GET | X | X
Station latest reading by `{stationId}` | station/latestDataByStationId/`{stationId}` | GET | X | X
Station Cached Daily Data | station/getScicropStationDataByDayOnStationDataT | POST | X | X
