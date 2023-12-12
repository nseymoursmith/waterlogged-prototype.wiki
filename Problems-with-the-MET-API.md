# MET datahub

[Datahub](https://www.metoffice.gov.uk/services/data/met-office-weather-datahub) is a relatively new platform that the MET office is building out to provide a modern programmatic API to access its services.

However the rollout of this service is in stages and to date, the service provides only weather forecasts, and does not provide historical weather observations, which we will need to calculate water needs.

A workaround for this might be possible: As part of the forecast data that is provided for any location, the API returns a set of 'parameters' that were used in that forecast. Those parameters include observations of precipitation amounts and rates for the hour previous to when the forecast was modelled.

If we kept a record of user's locations, we could set a background process to collect this data for those locations. This is a rather complex solution, and doesn't seem like it would scale well (not that that matters at the moment).

# MET datapoint

[Datapoint](https://www.metoffice.gov.uk/services/data/datapoint) is the only service the MET office currently provides to access local weather observations as well predictions. Unfortunately precipitation amounts and rates are not part of this data (only %chance of precipitation in the forecast, and what type of precipitation in observations).

Nevertheless I made some documentation about how to access it before I realised this:

The [Getting Started](https://www.metoffice.gov.uk/services/data/datapoint/getting-started) page on the MET website will guide you through how to register for and obtain an API key, after which you can access resources using that key:

> All DataPoint resources have a base URL of http://datapoint.metoffice.gov.uk/public/data/ and must be requested with your API key as a query in the format:

`http://datapoint.metoffice.gov.uk/public/data/{resource}?key={APIkey}`

>'resource' must be replaced with a keyword from the documentation.

> For example, to get a three-hourly five-day forecast for Dunkeswell Aerodrome:

`http://datapoint.metoffice.gov.uk/public/data/val/wxfcs/all/xml/3840?res=3hourly&key=01234567-89ab-cdef-0123-456789abcdef`

# Which 'resources' do we need to access?

The sources we can access are described in the datapoint [product documentation](https://www.metoffice.gov.uk/services/data/datapoint/datapoint-products). The relevant sources appear to be:

- [UK 3-hourly site-specific forecast](https://www.metoffice.gov.uk/services/data/datapoint/uk-3-hourly-site-specific-forecast), "A quality controlled forecast datafeed out to 5 days"
- [UK hourly site-specific observations](https://www.metoffice.gov.uk/services/data/datapoint/uk-hourly-site-specific-observations) "Hourly observations for the last 24 hours"

Unfortunately as mentioned, these do not provide precipitation amounts or rates that we need.
