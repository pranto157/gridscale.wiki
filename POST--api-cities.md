## Create a New City

Create a new city in the database.

### Endpoint

`POST http://127.0.0.1:1337/api/cities`

### Payload

- **city_uuid** (required): Unique identifier for the city (string, UUID format).
- **name** (required): Name of the city.
- **geo_location_latitude** (required): Latitude of the city (numeric).
- **geo_location_longitude** (required): Longitude of the city (numeric).
- **beauty** (required): Beauty level of the city. Possible values: `ugly`, `average`, `gorgeous`.
- **population** (required): Population count of the city (numeric).
- **allied_cities** (optional): List of UUIDs of allied cities.

Example Payload:

```json
{
  "city_uuid": "string",
  "name": "string",
  "geo_location_latitude": 0,
  "geo_location_longitude": 0,
  "beauty": "Ugly",
  "population": 0,
  "allied_cities": [
    "string"
  ]
}
```

### cURL Request

```
curl -X POST -H "Content-Type: application/json" -d '{
  "name": "Berlin",
  "geo_location_latitude": 52.52,
  "geo_location_longitude": 13.4,
  "beauty": "gorgeous",
  "population": 3200000
}' "http://127.0.0.1:1337/api/cities"
```

### Response

```
{
    "city_uuid": "219a7c33-03df-4b80-b282-d27534bb177c",
    "name": "Berlin",
    "geo_location_latitude": 52.52,
    "geo_location_longitude": 13.4,
    "beauty": "gorgeous",
    "population": 3200000,
    "allied_cities": []
}
```


### Validation
```
{
    "message": "Validation error",
    "errors": {
        "geo_location_latitude": [
            "Must be greater than or equal to -90 and less than or equal to 90."
        ],
        "beauty": [
            "Must be one of: ugly, average, gorgeous."
        ],
        "allied_cities": [
            "Allied City with UUID 'string' does not exist"
        ]
    }
}
```



