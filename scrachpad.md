Table of Contents
=================

    * [Introduction](#introduction)
    * [Request and Response](#request-and-response-)
    * [Producers](#producers)
    * [Geographical area](#geographical-area)
    * [Location](#location)
        * [Example 1](#-example-1)
        * [Example 2](#example-2-)
        * [Example 3](#-example-3)
    * [Area](#-area)
        * [Example 1](#-example-1-)
        * [Example 2](#-example-2-)
        * [Example 3](#-example-3-)
    * [Path](#-path-)
        * [Example 1](#-example-1--1)
        * [Example 2](#-example-2)
        * [Example 3](#-example-3--1)
        * [Example 4](#-example-4)
    * [Time Period](#-time-period-)
        * [Example 1](#-example-1--2)
        * [Example 2](#-example-2--1)
        * [Example 3](#-example-3--2)
        * [Example 4](#-example-4-)
    * [Data](#data-)
    * [Additional fields](#-additional-fields-)
        * [Example 1](#-example-1--3)
    * [Functions](#-functions-)
      * [Aggregate functions over an area](#-aggregate-functions-over-an-area)
        * [Example](#-example-)
      * [Aggregate functions over a time interval](#-aggregate-functions-over-a-time-interval)
        * [Example](#-example--)
      * [Aggregate functions over an area and time](#aggregate-functions-over-an-area-and-time)
        * [Example](#-example---1)
    * [Response](#-response)
        * [Example](#-example--1)
      * [Field formats for the response](#-field-formats-for-the-response-)
    * [Configuration](#configuration-)
      * [Main configuration file](#main-configuration-file)
      * [Plugin configuration file](#-plugin-configuration-file-)


<h2> Additional fields </h2>

It is possible to  request the data fields (parameters) that the TimeSeries plugin automatically generates based on the timestamp, the selected location, etc., and also the data fields that are independent of the data. The first table contains the parameters that can be generated  independent of the data and the second table contains parameters that have to be computed either from the data or by using other parameters. So we name the parameter of the first table as "independent parameter" and that of the second table as "computed parameter". 


|Independent Parameter|Description|
|---------------------|------------|
| level |The level value of the requested fields.|
| latitude | The latitude of the geographical location.|
| longitude | The longitude of the geographical location. |
| lonlat | The longitude and the latitude of the geographical location. |
| latlon | The latitude and the longitude of the geographical location. |
| nearlatitude | Last used latitude. |
| nearlongitude | Last used longitude. |
| nearlonlat | Last used longitude and latitude.|
| nearlatlon | Last used latitude and longitude. |
| elevation | The elevation of the geographical location expressed in meters. |
| sunelevation | The angle of the sun's elevation. |
| sundeclination |The angle of the sun's declination.|
| sunazimuth | The angle of the sun azimuth. |
| dark |Darkness indicator (1 = dark, 0 = not dark) |
| sunrise | Time of the local sunrise. |
| sunset | Time of the local sunset. |
| noon | Time of the local noon. |
| sunrisetoday | Sunrise indicator (1 = the sun rises today, 0 = the sun will not rise today) |
| sunsettoday |Sunset indicator (1 = the sun goes down today, 0 = the sun will not go down  today) |
| daylength | The length of the day expressed in minutes. |
| moonphase | The illumination fraction of the moon.|
| moonrise | Time of the local moonrise. |
| moonrise2 | Time of the local moonrise (if there is an earlier moonrise in the same day) |
| moonset | Time of the local moonset.|
| moonset2 | Time of the local moonset (if there is an earlier moonset in the same day) |
| moonrisetoday | Moonrise indicator (1 = the moon rises today, 0 = the moon will  not rise today) |
| moonrise2today | Moonrise indicator (1 = the moon rises twice today, 0 = the moon will not rise twice today) |
| moonsettoday | Moonset indicator (1 = the moon goes down today, 0 = the moon will not go down today) |
| moonset2today | Moonset indicator (1 = the moon goes down twice today, 0 = the moon will not  go down twice today) |
| moonup24h | Moon up indicator (1 = the moon is up all day, 0 = the moon is not up all day) |
| moondown24h | Moon down indicator (1 = the moon is down all day, 0 = the moon is not down all day) |
| time | Local time in the selected time zone. The format can be specified with the "timeformat" parameter. |
|localtime | Local time (ignoring the tz option). The format can be specified with the "timeformat" parameter. |
| utctime | UTC time (ignoring the tz option). The format can be specified with the "timeformat" parameter. |
| origintime | Origin time in the selected time zone. The format can be specified with the "timeformat" parameter. |
| modtime | Modification time in the selected time zone. The format can be specified with the "timeformat" parameter.|
| mtime | Same as "modtime".|
| epochtime | Unix epoch time (the number of seconds that have elapsed since January 1, 1970) |
| isotime | Local time in the selected time zone expressed in the ISO format (YYYYMMDDTHHMISS) |
| xmltime | Local time in the selected time zone expressed in the XML format (YYYY-MM-DDTHH:MI:SS) |
| wday | The abbreviation of the week day (Sun, Mon, etc.). The used language can be set by the "locale" parameter (e.g.  locale=fi_FI) |
| weekday | The name of the week day (Sunday, Monday, etc.). The used language can be set by the "locale" parameter (e.g.  locale=fi_FI) |
| mon | The abbreviation of the month name (Jan, Feb, etc.). The used language can be set by the "locale" parameter (e.g. , locale=fi_FI) |
| month | The name of the month (January, February, etc.). The used language can be set by the "locale" parameter (e.g.  locale=fi_FI) |
| place | The name of the place that was used in the "place" parameter. If the parameter was not used then this contains the location coordinates (longitude, latitude) |
| name | The name of the location. This information was returned by the GeoEngine module according to the location coordinates. |
|geoid | The geo-id of the location. This information was returned by the GeoEngine module according to the location coordinates. |
| country | The name of the country. This information was returned by the GeoEngine module according to the location coordinates. |
| iso2 | The ISO country code. This information was returned by the GeoEngine module according to the location coordinates. |
| region |The name of the region. This information was returned by the GeoEngine module according to the location coordinates. |
|tz | Time zone used in the time field. |
| localtz | Time zone of the geographical location. |


The table with the computed parameters is given below.

|Computed Parameter|Description|
|------------------|-----------|
|WindCompass8 | The wind direction expressed in 8 main wind directions (N,NE,E,...,NW) |
| WindCompass16 | The wind direction expressed in 16 main wind directions. |
| WindCompass32 | The wind direction expressed in 32 main wind directions. |
| Cloudiness8th | The cloud cover expressed by value range 0 - 8 (0 = no clouds, 8 = fully covered) |
| ApparentTemperature | The "feel like" temperature calculated from the temperature, the relative humidity and the wind speed values. |
| FeelsLike | Same as "ApparentTemperature". |
| WindChill | The wind chill in degree Celsius. |
| SummerSimmerIndex | Effect of heat on how the temperature feels like. |
| SSI | Same as "SummerSimmerIndex". |
| Weather | Text description of the weather like "heavy rain", "sunny", "partly cloudy", etc. These descriptions are available in the following languages: Finnish (fi), English(en), Swedish (sv), Estonian (et). You can define the language in the request with the "lang" parameter (e.g. "lang=en") |

<h4> Example 1 </h4>
This request fetches values for the following fields: name, time, temperature, WindCompass8. 
<pre><code> http://opendata.fmi.fi/timeseries?producer=opedatadata&place=Turku&param=name,time,temperature,WindCompass8 </code></pre>
