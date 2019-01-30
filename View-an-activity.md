### View an Activity

### URL
http://{{host}}/activities/{activityId}

### Http Method
GET

### Headers

None.

### Http Status Codes

- 404: Not Found -> activity does not exist
- 400: Bad Request -> activity id is invalid

### Request 
- Request
```bash
curl -X GET http://localhost:3000/activities/b1aa76c0-1240-4f7a-8a35-1a5ef9c26221
```
- Response
```json
{
    "capacity": 2,
    "location": {
        "country": "France",
        "phoneNumber": "0615372839",
        "city": "Paris",
        "street": "51 Avenue de Iéna",
        "postalCode": 75008
    },
    "services": [],
    "pictures": [
        "http://covsf.com/assets/site/img/key-images/fitness-swimming.jpg"
    ],
    "activityId": "b1aa76c0-1240-4f7a-8a35-1a5ef9c26221",
    "nbVotes": 24,
    "name": "Petites histoires sur les quais de Seine",
    "language": "fr",
    "mark": 2.9,
    "category": "loisir",
    "description": "Fourth Activity, cooking sushis in the city with friends, get to eat your passionate meals.",
    "price": 30,
    "duration": 1,
    "availabilities": [
        {
            "activityId": "b1aa76c0-1240-4f7a-8a35-1a5ef9c26221",
            "end": "2019-02-05T14:00:00",
            "availabilityId": "28baf294-8af9-4bc0-aa8f-b6e3c77bce82",
            "start": "2019-02-05T12:00:00"
        }
    ]
}
```

