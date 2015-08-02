# Thunder APIS

## Getting the Weather

### Forecasts
Responds to `GET` `http://{domain here}/api/weather/forecast`
Sends the next 10 days' (including today's) weather forecast.

If a given city doesn't fails on lookup, the default city of "wellington-city"
			will be used instead.

URL Params:
    city - optional param to find the weather for a city (default is "wellington-city").

Data Sent:
    a json array in the following format;

    
    [
        {
	    "date": str,
		"dayOfWeek": str,
		"shortDayOfWeek": str,
		"forcast": str,
		"forcastWord": str,
		"maxTemp": int,
		"minTemp": int
	},
	...
    ]

This array is sorted so the first element is today's weather and tomorrows the next, and so on.


### History 


 Responds to GET http://{domain here}/api/weather/history
 Sends the last 32 days' (including today's) weather data.

 If a given city doesn't fails on lookup, the default city of "wellington-city"
			will be used instead.

 URL Params:
    city - optional param to find the weather for a city (default is "wellington-city").

 Data Sent:
    a json array in the following format;

    [
	{
	"date": str,
	"maxTemp": int,
	"minTemp": int
	},
	...
    ]
This array is sorted so the first element is the weather 31 days ago, and so on.
Note: at this time "NA" is a possible value for either of the temperature values.\

## Getting Powershop

### Authenticating User

Make a `GET` request to `/api/powershop/auth` no arguments are needed


### Getting Usage Data

Make a `GET` request to `/api/powershop/usage_data` with the parameters:

##### Parameters

* `start_date`: The start date of the data, in the format `YYYY-MM-DD`
* `start_date`: The end date of the data, in the format `YYYY-MM-DD`
* `token`: The OAuth key the user was given after authentication

##### Returns

A JSON in the format as described in [Powershop's API documentation](https://github.com/powershop/powershop-api/blob/master/doc/Powershop%20API%20v2.0.pdf?raw=true)