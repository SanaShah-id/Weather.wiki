Welcome to the Weather wiki!
# hourly weather update/{specific location}

Returns information about rain, humidity, temperature and wind forecast at a specific location, including the measurement of average rainfall, humidity, wind direction, and clouds.

`{specific location ID}` refers to the ID for the location you want to look up. All location ID codes are available from our site.

## Endpoint definition

`hourly weather update/{specific location}`

## HTTP method

<span class="label label-primary">GET</span>

## Parameters

| Parameter | Description | Data Type |
|-----------|------|----------|
| days | *Optional*. The number of days to include in the response. Default is 3. | integer |
| time | *Optional*. If you include the time, then only the current hour will be returned in the response.| integer. Unix format (ms since 1970) in UTC. |

## Sample request

```
curl -I -X GET
"https://api.openhourlyweather.org/data/2.5/surfreport?zip=95050&appid=APIKEY&units=imperial&days=2"
```

(In the above code, replace `APIKEY` with your actual API key.)

## Sample response

```json
{
    "weather update": [
        {
            "location": "Dubai",
            "monday": {
                "1pm": {
                    "temp": 35,
                    "rain": 0,
                    "clouds": 20,
                    "humidity": 30,
                    "recommendation": "its a hot day!"
                },
                "2pm": {
                    "temp": 35,
                    "rain": 0,
                    "clouds": 20,
                    "humidity": 30,
                    "recommendation": "its a hot day!"
                },
                "3pm": {
                    "temp": 35,
                    "rain": 0,
                    "clouds": 20,
                    "humidity": 30,
                    "recommendation": "its a hot day!"
                }
            }
        }
    ]
}
```