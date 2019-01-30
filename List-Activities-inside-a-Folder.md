### List Folders

List all folders inside a travel band

### URL
http://{{host}}/travel-bands/{travelBandId}/folders/{folderId}/activities

### Http Method
GET

### Headers

None.

### Http Status Codes

- 404: either folderId or travelBandId does not exist
- 400: either folderId or travelBandId is an invalid UUID

### Request 
- Request
```bash
curl -X GET http://localhost:3000/travel-bands/15a992e1-8d3f-421e-99a3-2ba5d2131d09/folders/2ab1a512-5d8d-43b7-8578-c730173391e1/activities
```
- Response
```json
[
    {
        "capacity": 4,
        "location": {
            "country": "France",
            "phoneNumber": "0615372839",
            "city": "Paris",
            "street": "44 Avenue Edison",
            "postalCode": 75013
        },
        "services": [],
        "folderId": "2ab1a512-5d8d-43b7-8578-c730173391e1",
        "pictures": [
            "https://cap.img.pmdstatic.net/fit/http.3A.2F.2Fprd2-bone-image.2Es3-website-eu-west-1.2Eamazonaws.2Ecom.2Fcap.2F2018.2F09.2F28.2F6dafdece-cfb9-4fa4-a1d9-ca1667b12222.2Ejpeg/750x375/background-color/ffffff/quality/70/special-immobilier-a-paris-2018-les-cartes-des-prix-arrondissement-par-arrondissement-1308957.jpg"
        ],
        "activityId": "1c6afe6d-230c-4528-bd7e-6f447912fee7",
        "nbVotes": 120,
        "name": "Cours de créations de croissanterie à la Parisienne",
        "language": "fr",
        "mark": 4.4,
        "travelBandId": "15a992e1-8d3f-421e-99a3-2ba5d2131d09",
        "category": "sport",
        "description": "First Activity, cross Paris in Bobsleigh, then second round with electric Scooters and then swimming through the magestic 'La Seine'",
        "price": 100,
        "id": "d56037bd-a548-4842-88e5-6812e88f7942",
        "duration": 1
    }
]
```

