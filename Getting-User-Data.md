## API
```
/api/user
```

## Fetching public user data
This api allows developers to fetch public user data from Firestore.

### Request
```
{
    uid    // user id
}
```

### Response
Parameters | Type | Description
--- | --- | ---
```
{
    firstname,    // first name of user
    lastname,    // last name of user
    _id    // _id of document
}
```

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
