### List Folders

List all folders inside a travel band

### URL
http://{{host}}/travel-bands/{travelBandId}/folders

### Http Method
GET

### Headers

None.

### Http Status Codes

None.

### Request 
- Request
```bash
curl -X GET http://localhost:3000/travel-bands/15a992e1-8d3f-421e-99a3-2ba5d2131d09/folders
```
- Response
```json
[
    {
        "name": "Parties",
        "description": "Folders for our activities about Parteyyyyy!",
        "isDefault": true,
        "folderId": "2ab1a512-5d8d-43b7-8578-c730173391e1",
        "thumbnailUrl": "https://seda.college/wp-content/uploads/party.jpg"
    },
    {
        "name": "Afternoon at the Beach",
        "description": "Propositions: What to do during our afternoon, beach volley/fiest",
        "folderId": "9a090e46-1d90-4b09-939e-1dd1f1a203f3",
        "thumbnailUrl": "https://activeforlife.com/content/uploads/2015/06/boy-girl-beach-ball.jpg"
    }
]
```

