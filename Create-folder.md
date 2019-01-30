### Create a folder

### URL
http://{{host}}/travel-bands/{travelBandId}/folders

### Http Method
POST

### Headers

None.

### Http Status Codes

- 404: Not Found -> travel band does not exist
- 400: Bad Request -> travel band id is invalid, or validation failed for folder

### Parameters

Request Body takes in the following parameters:
- `name` (string|required): Name of the folder to create, must be unique for a travel band
- `description` (string|optional): Description of the folder

### Request 
- Request
```bash
curl -X POST http://localhost:3000/travel-bands/15a992e1-8d3f-421e-99a3-2ba5d2131d09/folders --data '{"name": "testing", "description": "description"}'
```
- Response
```json
{
    "folderId": "429c13b8-7a48-45c7-96d7-77f99d99fe65",
    "name": "Nights in Paris",
    "description": "Holidays in Paris are gonna be great"
}
```

- Response with invalid name:
```json
{
    "message": "Le dossier est invalide",
    "errors": [
        "Le nom du dossier est requis",
        "Le nom du dossier doit contenir au moins 3 caractères"
    ]
}
```

