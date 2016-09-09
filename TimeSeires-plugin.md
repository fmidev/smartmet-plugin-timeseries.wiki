## Introduction

The TimeSeries plugin offers a convenient way to fetch the meteorological time series information over the Web using the HTTP protocol according to a specific time or time interval chosen by the user. The basic idea is that the HTTP request contains the parameters needed to obtain the information in response to a query. In addition, it contains parameters needed for processing the result and formatting the output.


The TimeSeries plugin can fetch data related to 1) meteorological observations as well as 2) meteorological forecasts. It fetches the observation data via the ObsEngine module and the forecast data is fetched via the QEngine module. So, these modules should be in place when using the TimeSeries plugin.


It is good to realize that the TimeSeries plugin queries meteorological data according to the data locations and the timestamps, but not according to the actual data values. For example, you can request data (observations or forecasts) from a location X in the time interval T1 to T2. However, you cannot request records with data field X values in a specific range V1 to V2.

## Request and Response 

A typical TimeSeries request contains the following parameters:

* Data source or service location
* Requested geographical location, area or path
* Requested time range (start time, end time)
* Response (output) format (ASCII, XML, HTML, etc.)
* Output fields and formats

The URL of the HTTP request contains the  parameters that are to be delivered to the TimeSeries plugin. For example, the following request fetches the temperature forecasted for the city of Turku:

<pre><code>http://data.fmi.fi/timeseries?format=debug&place=Turku&param=name,time,temperature</code></pre>

The request query starts with a "service location?", and is followed by one or more parameters given as name-value pairs separated by the ampersand (&) character. The format of the parameters is similar to that of  HTTP GET request. 

 The response could look like this 
| name | time | temperature |
| Turku | 20160907T110000 |19 |
| Turku | 20160907T120000 |20 |
| Turku | 20160907T130000 |20 |

The TimeSeries plugin uses these parameters to call the QEngine or ObsEngine that provides the actual query interface needed to access the meteorological time series data.  Please note that if the 'servicelocation'  is data.fmi.fi, then you have to provide your 'fmi_apikey' to get the data requested.

The TimeSeries plugin returns a "HTTP error messsage":https://www.w3.org/Protocols/HTTP/HTRESP.html   if the request process fails

## Producers
Generally meteorological information is obtained from different sources or they are generated using different forecast models. In this document we refer to these sources as producers and different producers produce different kind of information. For example, some producers may produce information related to air and weather (temperature, pressure, wind,  rain, etc) whereas some others may produce information related to seas and lakes (temperature, water level, ice cover, etc.). It is also possible that some producers provide only meteorological observations whereas some others also provide meteorological forecasts. So the user when requesting the data using the TimeSeries plugin  should be aware of the available producers and about the data they are producing.

The name(s) of the producer(s) can be defined using the 'producer' parameter in the request. If no producer is defined then the QEngine/ObsEngine module tries to find a valid data based on the requested location.

TimeSeries plugin can fetch data from several producers using a single request by giving the names of the producers separated by a comma (e.g. producer=fmi,hirlam') or a semicolon(e.g. producer=fmi;road). The semicolon is used separate the producers in time whereas the comma separates the producers by area.

## Geographical area

Meteorological information is usually bounded to a certain geographical area or a location. This means that almost all meteorological records contain location coordinates. In order to query this kind of information we have to define the geographical location(s) or the area(s) from where we want to get the data. As long as the location information is stored in using actual coordinates, the simplest way to fetch this information is to use exact coordinates in the request. 

When using exact coordinates, the most challenging task is to define the coordinates of the geographical area from where we want to fetch the information. It is not difficult to define the coordinates if the area is circular or rectangular in shape. But in many cases, the requested area is  a polygon as in the case of city borders or lakes, it is challenging to define the exact coordinates. So usually for the polygon-shaped areas, the coordinates are predefined in a database and can be referenced by a location name  or an identifier (id). 
So when requesting the data from the TimeSeries plugin it is enough to remember the location name or the id. The TimeSeries plugin uses the location name or the id  to fetch the actual coordinates from the PostGIS database and  then it uses these coordinates to  query the  information from the QEngine and ObsEngine modules.

## Location
In this context, a location refers to a certain point or a place with exact geographical coordinates. When requesting meteorological data with an exact location we probably want to get data from a certain meteorological station for which we know the coordinates, name or id.

If we want to get the meteorological data around a given location, we need to provide the coordinates of the center of the geographical area and  the radius which defines how wide the circular area is to the TimeSeries plugin request.   If the radius is missing then the location refers to the exact coordinates. The radius can be defined as a part of the location parameter value separated by a colon(:) character.  