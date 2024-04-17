
# NOTE: not going to use this API in the end
This api only provides non-aggregated data and it looks like it would be hard work to do our own aggregations when open-meteo.com already does this and provides a free non-commercial API. See documentation of that API for details

# Using the openweather.co.uk API

API call:

    https://api.openweathermap.org/data/3.0/onecall/day_summary?lat={lat}&lon={lon}&date={date}&appid={API key}
    lat: latitude
    lon: longitude
    date: `YYYY-MM-DD`
    appid: API key

Example call:

    https://api.openweathermap.org/data/3.0/onecall/day_summary?lat=60.45&lon=-38.67&date=2023-03-30&tz=+03:00&appid={API key}

I found that when I called using curl I had to add the API key in the header *as well* as in the call as above:

    curl --header 'Authorization: Basic {API key}==' 'https://api.openweathermap.org/data/3.0/onecall/day_summary?lat=50&lon=0&date=2024-02-06&appid={API key}'

openweather.co.uk provides "aggregated weather data for a particular date from 2nd January 1979 till long-term forecast for 1,5 years ahead". This is handy for us because:

- We need to aggregate data anyway so having it already aggregated per day saves us work
- We can use a single API call to access historical and predicted data

The API limit is 1000 calls per day before paying 0.0012p per call.

The relevant response fields for the evapotranspiration calculation are:

- `cloud_cover` Cloud related information
> `afternoon` Cloud cover in percent at 12:00 for the date specified in the request
- `humidity` Humidity related information
> `afternoon` Relative humidity in percent at 12:00 for the date specified in the request
- `precipitation` Precipitation related information
> `total` Total amount of liquid water equivalent of precipitation for the date specified in the request
- `pressure` Atmospheric pressure related information
> `afternoon` Atmospheric pressure at 12:00 for the date specified in the request
- `temperature` Temperature related information
> `min` Minimum temperature for the date specified in the request
> `max` Maximum temperature for the date specified in the request
- `wind` Wind speed related information
> `max` Maximum wind speed related information

