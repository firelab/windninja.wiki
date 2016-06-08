# Mesonet API
## Documentation
http://synopticlabs.org/api/mesonet/

## In WindNinja
Currently WindNinja uses the following variables from a station, wind speed, wind direction, air temperature, solar radiation, cloud layer codes.

Station Fetcher only fetches information from the RAWS and NWS/FAA networks currently. For information on which networks are available via the Mesonet API see [mesonames.csv](https://github.com/firelab/windninja/blob/station-fetch/data/mesonames.csv) (located in the station-fetch branch under data).

station-fetch also interprets NWS/FAA cloud codes as cloud cover through the following table
<table>
<tr><th>NOAA</th><th>Mesonet</th><th>okta</th><th>CloudCover</th></tr>
<tr><td>FEW</td><td>6</td><td>2/8</td><td>.25</td></tr>
<tr><td>FEW</td><td>6</td><td>2/8</td><td>.25</td></tr>


