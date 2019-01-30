### Share activity to a Travel Band / Folder

### URL
http://{{host}}/activities/{activityId}/share

### Http Method
POST

### Headers

None.

### Http Status Codes

- 404: Not Found -> travel band/folder/activity does not exist
- 400: Bad Request -> travel band/folder/activity id is invalid, or activity has already been shared to given folder

### Parameters

Request Body takes in the following parameters:
- `travelBandId` (string|required): ID of the travel band where the activity will be shared
- `folderId` (string|optional): ID of the folder where the activity will be shared. If not provided, the activity is shared to the default folder (property `isDefault` inside a folder).

### Request 
- Request
```bash
curl -X POST http://localhost:3000/activities/b1aa76c0-1240-4f7a-8a35-1a5ef9c26221/share --data '{"travelBandId": "15a992e1-8d3f-421e-99a3-2ba5d2131d09"}'
```
- Response
```json
{
    "shared": true,
    "activity": {
        // ...
    }
}
```

