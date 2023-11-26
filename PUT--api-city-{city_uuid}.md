## Update City Details by UUID

Modify details of a specific city based on its UUID.

### Endpoint

`PUT http://127.0.0.1:1337/api/city/{city_uuid}`

### Path Parameters

- **city_uuid** (required): The unique identifier (UUID format) of the city to be updated.

### Request Payload

The payload should contain the updated city information:

```json
{
  "allied_cities": [
    "string"  # UUIDs of allied cities
  ],
  "beauty": "Ugly",  # Beauty level of the city (ugly, average, gorgeous)
  "geo_location_latitude": 0,  # Latitude value of the city
  "geo_location_longitude": 0,  # Longitude value of the city
  "name": "string",  # Name of the city
  "population": 0  # Population count of the city
}
```

### cURL Request
```
curl -X PUT "http://127.0.0.1:1337/api/city/57734906-5f0b-48bb-9126-2ad63f2a86ee" \
-H "accept: application/json" \
-H "Content-Type: application/json" \
-d "{ \"allied_cities\": [ \"ecdac410-7861-4048-aaef-5dc3aa4be838\" ]}"
```

### Response
```
{
  "city_uuid": "57734906-5f0b-48bb-9126-2ad63f2a86ee",
  "name": "Sylhet",
  "geo_location_latitude": -70,
  "geo_location_longitude": 100,
  "beauty": "ugly",
  "population": 1200,
  "allied_cities": [
    "ecdac410-7861-4048-aaef-5dc3aa4be838"
  ]
}
```

### Validation 
```
{
  "message": "Validation error",
  "errors": "City with UUID 'ecdac410-7861-4048-aaef-5dc3aa4be838dd' does not exist in the database"
}
```
rest are same as `POST` request.