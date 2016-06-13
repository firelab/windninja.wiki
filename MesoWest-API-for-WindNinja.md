# Mesonet API
## Mesonet API Documentation
http://synopticlabs.org/api/mesonet/

## In WindNinja
Currently WindNinja uses the following variables from a station, wind speed, wind direction, air temperature, solar radiation, cloud layer codes.

Station Fetcher only fetches information from the RAWS and NWS/FAA networks currently. For information on which networks are available via the Mesonet API see [mesonames.csv](https://github.com/firelab/windninja/blob/station-fetch/data/mesonames.csv) (located in the station-fetch branch under data).

station-fetch also interprets NWS/FAA cloud codes as cloud cover through the following table
<table>
<tr><th>NOAA</th><th>Mesonet</th><th>okta</th><th>CloudCover</th></tr>
<tr><td>FEW</td><td>6</td><td>2/8</td><td>25</td></tr>
<tr><td>SCT</td><td>2</td><td>4/8</td><td>50</td></tr>
<tr><td>BKN</td><td>3</td><td>6/8</td><td>75</td></tr>
<tr><td>OVC</td><td>4</td><td>8/8</td><td>100</td></tr>
<tr><td>CLR</td><td>1</td><td>0/8</td><td>0</td></tr>
</table>

For information on how this conversion was done and how it is used in station-fetch, 
see this [comment](https://github.com/firelab/windninja/blob/station-fetch/src/ninja/pointInitialization.cpp#L1077)

## Using StationFetch

StationFetch works by building a url to access the Mesonet API. The data is then downloaded and saved as a csv file.
There are different ways of accessing and downloading data from the API. All of these can be specified in[stationFetch.cfg](https://github.com/firelab/windninja/blob/station-fetch/data/stationFetch.cfg).

### For All Fetching Types

All fetching types require a time period. If you want the latest data and a given number of hours back. Set "latest" to "true" and specify the number of hours for the field "forecast_duration". If you want a specific start and end time, set "latest" to "false" and use the "time" fields. "time_1_" is the start time and "time_2_" is the stop time. 

### Single Station

If you know a station and its ID, simply set "fetch_type" to "single". and specify the station ID under "fetch_station_name"

### Multiple Stations  





