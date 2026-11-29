<p align="center"><img src="https://raw.githubusercontent.com/pixlcore/xyplug-weather/refs/heads/main/logo.png" height="108" alt="Weather"/></p>
<h1 align="center">Weather Forecast</h1>

A simple weather plugin for the [xyOps Workflow Automation System](https://xyops.io). It fetches current conditions and forecasts from the free [Open-Meteo](https://open-meteo.com) API, enhances the response with summary text plus separate emoji fields, and returns structured JSON in the job output `data` payload.

## Requirements

- npx

## Data Collection

- The worker caches postal code lookups in its temporary directory. The xyOps job log includes the requested postal code or coordinates and the data Open-Meteo returns.
- Open-Meteo may log requests per their own policies.

## Parameters

Either `postal_code` or `latitude`/`longitude` is required.

- `postal_code`: Postal/ZIP code.
- `latitude`: Decimal latitude.
- `longitude`: Decimal longitude.
- `temperature_unit`: `fahrenheit` or `celsius`.
- `windspeed_unit`: `mph`, `kmh`, `ms`, or `kn`.
- `precipitation_unit`: `inch` or `mm`.
- `timezone`: Any valid IANA timezone (e.g. `America/Los_Angeles`) or `auto`.
- `air_quality`: Enable current and hourly air quality data, including European and U.S. AQI (defaults to true).
- `forecast_days`: Number of days to return (defaults to 7).
- `forecast_hours`: Number of hourly entries to return (defaults to 24).
- `timeout_ms`: Request timeout in milliseconds.

## Output

Open the job log to see each geocoding, forecast, and air quality request. The plugin writes the GET URL and timeout to stdout before connecting. When a response arrives, it logs the HTTP status and message, response headers, full response body, and elapsed time. It masks the configured API key and sensitive header values.

If a request fails, the log and job description include the HTTP status and Open-Meteo's reason when available. If the connection fails before an HTTP response arrives, they include the underlying network error reported by Node.js. An optional air quality failure appears as a warning in the log and in `data.air_quality.error`, so the job can still return the forecast.

The plugin returns:

- `location`: Latitude, longitude, timezone, elevation.
- `current`: Current weather plus `summary` and `emoji` fields.
- `daily`: Daily arrays plus per-day summary lines and per-day emoji.
- `hourly`: Hourly arrays (next `forecast_hours`) plus per-hour summary lines and per-hour emoji.
- `air_quality`: Current and hourly air quality data (only when enabled).
- `units`: Units returned by Open-Meteo.

Wind gusts are included by default at all three time scales:

- `current.wind_gusts_10m`: Current gusts at 10 meters above ground.
- `hourly.wind_gusts_10m`: Hourly gusts at 10 meters, as the maximum over the preceding hour.
- `daily.wind_gusts_10m_max`: Maximum gusts for each day.

Gusts use your selected `windspeed_unit` and appear in the current, hourly, and daily summary text. Their units are also returned under `units.current`, `units.hourly`, and `units.daily`, using the corresponding field names above. Missing or null gust values are omitted from summary text.

See the [Open-Meteo weather variable definitions](https://open-meteo.com/en/docs#hourly-parameter-definition) for details. Existing current weather fields such as `temperature`, `windspeed`, and `weathercode` keep their original names.

The following weather details are also included by default:

| Detail | Current and hourly field | Daily field |
| --- | --- | --- |
| Precipitation probability | `precipitation_probability` | `precipitation_probability_max` |
| Sunrise and sunset | Available in the daily block | `sunrise`, `sunset` |
| UV index | `uv_index` | `uv_index_max` |
| Cloud cover | `cloud_cover` | Not requested |
| Visibility | `visibility` | Not requested |
| Dew point | `dew_point_2m` | Not requested |
| Sea-level pressure | `pressure_msl` | Not requested |

Current and hourly summaries include these numeric details when available. Daily summaries include precipitation probability, maximum UV, sunrise, and sunset. Sunrise and sunset timestamps use the response's `location.timezone`; the summary displays their local time using a 24-hour clock. Missing or null values are omitted from the added summary details, while zero values are retained. Check the corresponding `units` block for the API-provided units, including visibility and pressure.

Visibility in summary text is shown in whole feet below 0.25 miles (1,320 ft), for example `Visibility 500 ft`. At or above 0.25 miles, it is shown in miles with one decimal place, for example `Visibility 21.6 mi`. The numeric `visibility` fields and their `units` entries retain the original API values and units.

With air quality enabled, `air_quality.current` contains a snapshot from the first forecast hour, and `air_quality.hourly` contains arrays for up to `forecast_hours` hours, capped at 168 hours and subject to data availability. Both contain `european_aqi`, `us_aqi`, PM10, PM2.5, carbon monoxide, nitrogen dioxide, sulphur dioxide, ozone, and UV data. `air_quality.units` describes the units of these fields.

The current air quality snapshot includes `european_aqi_label` and `us_aqi_label` when the respective index is available. These scales have different thresholds, so their labels can differ for the same location. For compatibility, `air_quality.current.aqi_label` and `current.aqi` continue to use European AQI. The current weather summary includes both AQI scales when available. See the [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api) for details.

Disabling `air_quality` skips the air quality request and output block. Weather UV data remains available through `current.uv_index`, `hourly.uv_index`, and `daily.uv_index_max`.

Example `data` payload from a run with `forecast_days: 2`, `forecast_hours: 2`, and `air_quality: true`. All returned fields are shown, including the expanded current `summary` and daily/hourly `line` properties. Emoji values use JSON Unicode escapes.

```json
{
	"location": {
		"latitude": 34.060257,
		"longitude": -118.23433,
		"timezone": "America/Los_Angeles",
		"elevation": 91
	},
	"current": {
		"time": "2026-11-28T23:00",
		"interval": 900,
		"temperature": 56.6,
		"windspeed": 5.1,
		"winddirection": 48,
		"wind_gusts_10m": 5.1,
		"is_day": 0,
		"weathercode": 3,
		"relative_humidity_2m": 54,
		"precipitation_probability": 0,
		"uv_index": 0,
		"cloud_cover": 93,
		"visibility": 113845.152,
		"dew_point_2m": 40.1,
		"pressure_msl": 1013.6,
		"summary": "Overcast, 56.6 °F, Wind 5.1 mp/h, Gusts 5.1 mp/h, Precip Chance 0%, UV Index 0, Cloud Cover 93%, Visibility 21.6 mi, Dew Point 40.1 °F, Pressure 1013.6 hPa, Air Quality AQI 69 (Poor), US AQI 83 (Moderate), Humidity 54%",
		"emoji": "\u2601\ufe0f",
		"humidity": 54,
		"aqi": 69
	},
	"daily": {
		"time": [
			"2026-11-28",
			"2026-11-29"
		],
		"temperature_2m_max": [
			73.5,
			72.1
		],
		"temperature_2m_min": [
			55,
			53
		],
		"rain_sum": [
			0,
			0
		],
		"showers_sum": [
			0,
			0
		],
		"snowfall_sum": [
			0,
			0
		],
		"precipitation_hours": [
			0,
			0
		],
		"precipitation_probability_max": [
			1,
			5
		],
		"sunrise": [
			"2026-11-28T06:37",
			"2026-11-29T06:38"
		],
		"sunset": [
			"2026-11-28T16:44",
			"2026-11-29T16:43"
		],
		"uv_index_max": [
			2.35,
			3.9
		],
		"weathercode": [
			3,
			3
		],
		"windspeed_10m_max": [
			5.8,
			6.6
		],
		"wind_gusts_10m_max": [
			8.9,
			11
		],
		"winddirection_10m_dominant": [
			49,
			1
		],
		"shortwave_radiation_sum": [
			8.91,
			10.79
		],
		"summaries": [
			{
				"date": "2026-11-28",
				"label": "Sat, Nov 28",
				"emoji": "\u2601\ufe0f",
				"description": "Overcast",
				"line": "Sat, Nov 28: Overcast, High 73.5 °F, Low 55 °F, Wind 5.8 mp/h, Max Gusts 8.9 mp/h, Precip Chance 1%, Max UV Index 2.35, Sunrise 06:37, Sunset 16:44"
			},
			{
				"date": "2026-11-29",
				"label": "Sun, Nov 29",
				"emoji": "\u2601\ufe0f",
				"description": "Overcast",
				"line": "Sun, Nov 29: Overcast, High 72.1 °F, Low 53 °F, Wind 6.6 mp/h, Max Gusts 11 mp/h, Precip Chance 5%, Max UV Index 3.9, Sunrise 06:38, Sunset 16:43"
			}
		]
	},
	"hourly": {
		"time": [
			"2026-11-28T23:00",
			"2026-11-29T00:00"
		],
		"temperature_2m": [
			56.6,
			55.8
		],
		"relativehumidity_2m": [
			54,
			54
		],
		"precipitation": [
			0,
			0
		],
		"precipitation_probability": [
			0,
			0
		],
		"uv_index": [
			0,
			0
		],
		"cloud_cover": [
			93,
			81
		],
		"visibility": [
			113845.152,
			113517.064
		],
		"dew_point_2m": [
			40.1,
			39.4
		],
		"pressure_msl": [
			1013.6,
			1013.7
		],
		"weathercode": [
			3,
			3
		],
		"windspeed_10m": [
			5.1,
			6
		],
		"wind_gusts_10m": [
			5.1,
			6.7
		],
		"winddirection_10m": [
			48,
			46
		],
		"summaries": [
			{
				"time": "2026-11-28T23:00",
				"label": "Sat, Nov 28, 11 PM",
				"emoji": "\u2601\ufe0f",
				"description": "Overcast",
				"line": "Sat, Nov 28, 11 PM: Overcast, 56.6 °F, Wind 5.1 mp/h, Gusts 5.1 mp/h, Humidity 54%, Precip Chance 0%, UV Index 0, Cloud Cover 93%, Visibility 21.6 mi, Dew Point 40.1 °F, Pressure 1013.6 hPa"
			},
			{
				"time": "2026-11-29T00:00",
				"label": "Sun, Nov 29, 12 AM",
				"emoji": "\u2601\ufe0f",
				"description": "Overcast",
				"line": "Sun, Nov 29, 12 AM: Overcast, 55.8 °F, Wind 6 mp/h, Gusts 6.7 mp/h, Humidity 54%, Precip Chance 0%, UV Index 0, Cloud Cover 81%, Visibility 21.5 mi, Dew Point 39.4 °F, Pressure 1013.7 hPa"
			}
		]
	},
	"air_quality": {
		"current": {
			"time": "2026-11-28T23:00",
			"pm10": 48.7,
			"pm2_5": 46.2,
			"carbon_monoxide": 561,
			"nitrogen_dioxide": 78.5,
			"sulphur_dioxide": 8.7,
			"ozone": 0,
			"uv_index": 0,
			"uv_index_clear_sky": 0,
			"european_aqi": 69,
			"us_aqi": 83,
			"aqi_label": "Poor",
			"european_aqi_label": "Poor",
			"us_aqi_label": "Moderate"
		},
		"hourly": {
			"time": [
				"2026-11-28T23:00",
				"2026-11-29T00:00"
			],
			"pm10": [
				48.7,
				45.8
			],
			"pm2_5": [
				46.2,
				43.9
			],
			"carbon_monoxide": [
				561,
				574
			],
			"nitrogen_dioxide": [
				78.5,
				75
			],
			"sulphur_dioxide": [
				8.7,
				7.4
			],
			"ozone": [
				0,
				0
			],
			"uv_index": [
				0,
				0
			],
			"uv_index_clear_sky": [
				0,
				0
			],
			"european_aqi": [
				69,
				68
			],
			"us_aqi": [
				83,
				84
			]
		},
		"units": {
			"time": "iso8601",
			"pm10": "μg/m³",
			"pm2_5": "μg/m³",
			"carbon_monoxide": "μg/m³",
			"nitrogen_dioxide": "μg/m³",
			"sulphur_dioxide": "μg/m³",
			"ozone": "μg/m³",
			"uv_index": "",
			"uv_index_clear_sky": "",
			"european_aqi": "EAQI",
			"us_aqi": "USAQI"
		}
	},
	"units": {
		"current": {
			"time": "iso8601",
			"interval": "seconds",
			"temperature": "°F",
			"windspeed": "mp/h",
			"winddirection": "°",
			"wind_gusts_10m": "mp/h",
			"is_day": "",
			"weathercode": "wmo code",
			"relative_humidity_2m": "%",
			"precipitation_probability": "%",
			"uv_index": "",
			"cloud_cover": "%",
			"visibility": "ft",
			"dew_point_2m": "°F",
			"pressure_msl": "hPa"
		},
		"daily": {
			"time": "iso8601",
			"temperature_2m_max": "°F",
			"temperature_2m_min": "°F",
			"rain_sum": "inch",
			"showers_sum": "inch",
			"snowfall_sum": "inch",
			"precipitation_hours": "h",
			"precipitation_probability_max": "%",
			"sunrise": "iso8601",
			"sunset": "iso8601",
			"uv_index_max": "",
			"weathercode": "wmo code",
			"windspeed_10m_max": "mp/h",
			"wind_gusts_10m_max": "mp/h",
			"winddirection_10m_dominant": "°",
			"shortwave_radiation_sum": "MJ/m²"
		},
		"hourly": {
			"time": "iso8601",
			"temperature_2m": "°F",
			"relativehumidity_2m": "%",
			"precipitation": "inch",
			"precipitation_probability": "%",
			"uv_index": "",
			"cloud_cover": "%",
			"visibility": "ft",
			"dew_point_2m": "°F",
			"pressure_msl": "hPa",
			"weathercode": "wmo code",
			"windspeed_10m": "mp/h",
			"wind_gusts_10m": "mp/h",
			"winddirection_10m": "°"
		}
	}
}
```

## Free Tier Limits

The Open-Meteo free tier is for **non-commercial use only**. The current API limits are:

- 600 calls / minute
- 5,000 calls / hour
- 10,000 calls / day
- 300,000 calls / month

Please note that this Plugin makes up to 3 API calls per run, because it may need to geocode a postal code, fetch the weather data, and then fetch the air quality data (optional).  So when evaluating limits, please adjust accordingly.

Open-Meteo may count a single HTTP request as multiple API calls when it requests more than 10 weather variables or more than two weeks of data. The plugin's expanded default fields can therefore consume more than one counted call per forecast request. See [Open-Meteo's call-counting explanation](https://open-meteo.com/en/pricing) when estimating usage.

If you have a commercial account, see "Commercial Plans" below for API Key usage.

## Local Testing

Use this sample JSON to run the plugin locally:

```json
{
	"xy": 1,
	"params": {
		"latitude": 34.052235,
		"longitude": -118.243683
	}
}
```

Or, use a postal code instead of latitude/longitude (requires an additional API call to geolocate):

```json
{
	"xy": 1,
	"params": {
		"postal_code": "95437"
	}
}
```

Pipe it into the plugin:

```sh
cat sample.json | node index.js
```

Or, without a file:

```sh
echo '{ "xy":1, "params": { "latitude":34.052235, "longitude":-118.243683 } }' | node index.js
```

## Commercial Plan

Open-Meteo offers commercial plans with higher rate limits and other features.  If you sign up for this, make sure to include your API Key as an environment variable named:

```
METEO_API_KEY
```

In xyOps, store this in a Secret Vault and map it to the `METEO_API_KEY` environment variable for the plugin.

## License

MIT
