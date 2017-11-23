## API
```
/api/user
```

## Fetching public user data
This api allows developers to fetch public user data from Firestore.

### Request
Parameters | Type | Description
--- | --- | ---
uid | String | user id

### Response
Parameters | Type | Description
--- | --- | ---
firstname | String | first name of the user
lastname | String | last name of the user
_id | String | _id of the document

### Sample

Request
```
{
    'uid': '2ftp6lEIvaOdLQo1O238VNwO6yC2'
}
```
Response
```
{
    'firstname': 'Christopher'
    'lastname': 'Wong'
    '_id': '2ftp6lEIvaOdLQo1O238VNwO6yC2'
}
```
