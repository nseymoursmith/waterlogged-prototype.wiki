# Why open-meteo?
Getting granular data from other services (openweather, met office, others) has proven to be quite difficult, and in the end the best way to use those services would be to aggregate hourly data into our own database, and then make evapotranspiration calculations using that data. To avoid that large amount of work, we can use open-meteo, since they already do it and provide free non-commercial access to their API.

We can get daily observations and forecasts for precipitation and evapotranspiration in a single call, allowing us to immediately calculated water loss/gain observations and forecasts to advise on watering requirements. To improve this we could also then apply modifications based on types of soil and plants, which can be researched in the document that open-meteo references for its evapotranspiration calculations:

https://marais.ch/doc/fao56.pdf

Open-meteo documentatation can be found here:

https://open-meteo.com/en/docs


# Open-meteo API Call

An example API call (no API key is required for non-commercial usage):

```
https://api.open-meteo.com/v1/forecast?latitude=50.8284&longitude=-0.1395&daily=precipitation_sum,et0_fao_evapotranspiration&timezone=Europe%2FLondon&past_days=7
```

This gives the following response:

```
{
  "latitude": 50.84,
  "longitude": -0.16000009,
  "generationtime_ms": 1.0440349578857422,
  "utc_offset_seconds": 3600,
  "timezone": "Europe/London",
  "timezone_abbreviation": "BST",
  "elevation": 42,
  "daily_units": {
    "time": "iso8601",
    "precipitation_sum": "mm",
    "et0_fao_evapotranspiration": "mm"
  },
  "daily": {
    "time": [
      "2024-04-10",
      "2024-04-11",
      "2024-04-12",
      "2024-04-13",
      "2024-04-14",
      "2024-04-15",
      "2024-04-16",
      "2024-04-17",
      "2024-04-18",
      "2024-04-19",
      "2024-04-20",
      "2024-04-21",
      "2024-04-22",
      "2024-04-23"
    ],
    "precipitation_sum": [
      0.7,
      0,
      0,
      0,
      0,
      1.7,
      6.4,
      0.1,
      0,
      0.7,
      0,
      0,
      1.2,
      0.6
    ],
    "et0_fao_evapotranspiration": [
      1.32,
      1.18,
      2.45,
      2.17,
      1.94,
      2.59,
      2.41,
      2.54,
      2.86,
      2.82,
      3.27,
      2.78,
      2.73,
      2.72
    ]
  }
}
```

This gives 7 days forecast and 7 days observations. The values of precipitation and evapotranspiration are continuous across this time range, starting from the date furthest back. We can modify the `longitude` and `latitude` of the call for different users.

# Calculations

The most basic output we can get from this should be as follows:

Calculate `precipitation_sum - et0_fao_evapotranspiration` for all the historical observations (in above call that's the first 7 entries), and sum them to get `current_water_level`. This can be displayed to the user.

Calculate `precipitation_sum - et0_fao_evapotranspiration` for all forecasts (in above call that's the last 7 entries), and sum them to get `predicted_water_level_input`. This can also be displayed to the user.

Calculate `current_water_level + predicted_water_level_input` to give `predicted_water_level_change`. This can be displayed to the user. If the the value of `predicted_water_level_change` is /negative/, then we can highlight the fact and recommend that the water deficit be made up by `x` watering cans per square meter (for example).
