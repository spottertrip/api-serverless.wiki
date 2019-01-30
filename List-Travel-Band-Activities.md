### List Travel Band Activities 

List all activities shared inside a travel band

### URL
http://{{host}}/travel-bands/{travelBandId}/activities

### Http Method
GET

### Headers

None.

### Http Status Codes

- 404: travel band does not exist with given ID
- 400: travel band is not valid UUID

### Request 
- Request
```bash
curl -X GET http://localhost:3000/travel-bands/15a992e1-8d3f-421e-99a3-2ba5d2131d09/activities
```
- Response
```json
[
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
        "folderId": "9a090e46-1d90-4b09-939e-1dd1f1a203f3",
        "pictures": [
            "https://www.lapleta.com/files-sbbasic/sr_lapleta_com/rafael-hotels-by-la-pleta-hotel-sushi-3.jpg"
        ],
        "activityId": "3afe37d5-41db-438a-9f51-8cd212d76d25",
        "nbVotes": 231,
        "name": "Confection de petits-déjeuner Parisien avec un chef cuisinier",
        "language": "fr",
        "mark": 3.8,
        "travelBandId": "15a992e1-8d3f-421e-99a3-2ba5d2131d09",
        "category": "loisir",
        "description": "Second Activity, cooking sushis in the city with friends, get to eat your passionate meals.",
        "price": 30,
        "id": "30b37451-b9b7-4ad2-8e54-9b9ae8f1cdda",
        "duration": 1
    },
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
        "folderId": "9a090e46-1d90-4b09-939e-1dd1f1a203f3",
        "pictures": [
            "https://www.washingtonpost.com/resizer/Qi0DWj2lS6KVcAoYIXRI2JvgTNE=/480x0/arc-anglerfish-washpost-prod-washpost.s3.amazonaws.com/public/HVRQDWUMLUI6RHKZ3TGCYDFLZ4.jpg"
        ],
        "activityId": "0dc3da16-82bd-4885-8b79-81d8bd735dad",
        "nbVotes": 476,
        "name": "Atelier « Vin, Bérêt, Croissant » dans une ancienne biscuiterie",
        "language": "fr",
        "mark": 4.4,
        "travelBandId": "15a992e1-8d3f-421e-99a3-2ba5d2131d09",
        "category": "sport",
        "description": "Third Activity, cross Paris in Bobsleigh, then second round with electric Scooters and then swimming through the magestic 'La Seine'",
        "price": 75,
        "id": "c5e9a26b-78b0-49b4-b9e5-82c7340fb672",
        "duration": 1
    },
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

