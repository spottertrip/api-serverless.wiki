### List Spotters inside a Travel Band

### URL
http://{{host}}/travel-bands/{travelBandId}/spotters

### Http Method
GET

### Headers

None.

### Http Status Codes

- 404: Not Found -> travel band does not exist
- 400: Bad Request -> travel band id is invalid

### Request 
- Request
```bash
curl -X GET http://localhost:3000/travel-bands/15a992e1-8d3f-421e-99a3-2ba5d2131d09/spotters
```
- Response
```json
[
    {
        "spotterId": "15a992e1-8d3f-421e-99a3-2ba5d2131d82",
        "username": "Antoine Masselot"
    }
]
```

