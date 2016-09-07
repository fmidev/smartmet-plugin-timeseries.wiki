## Introduction
The TimeSeries plugin offers a convenient way to fetch the meteorological time series information over the Web using the HTTP protocol according to a specific time or time interval chosen by the user. The basic idea is that the HTTP request contain the parameters needed to obtain the information in response to the query (i.e., time range, geographical area, etc. In addition, it contains parameters needed for processing the result and formatting the output.

The TimeSeries plugin can fetch data related to 1) meteorological observations as well as 2) meteorological forecasts. It fetches the observation data via the ObsEngine module and the forecast data is fetched via the QEngine module. So, these modules should be in place when using the TimeSeries plugin.

It is good to realize that the TimeSeries plugin queries meteorological data according to the data locations and the timestamps, but not according to the actual data values. For example, you can request data (=observations or forecasts) from a location X in the time interval T1 to T2. However, you cannot request records with data field X values in a specific range V1 to V2.

