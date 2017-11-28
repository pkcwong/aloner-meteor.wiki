## API
```
/api/events
```

## Create an event
This API allows clients to create events.

### Request
```
POST /api/events HTTP/1.1
Host: aloner-meteor.herokuapp.com
Content-Type: application/json

{
    'method': 'create',
    'token': <TOKEN>,
    'category': <CATEGORY>,
    'description': <DESCRIPTION>,
    'location': <LOCATION>,
    'quota': <QUOTA>,
    'time': {
        'start': <START>,
        'end': <END>
    }
}
```
### Response
```
{}
```
### Remarks
Parameter | Description
--- | ---
token | Firebase auth token

## Enroll into event
This API toggles a user's enrollment confirmation status. Note that event owners are automatically enrolled by default.

### Request
```
POST /api/events HTTP/1.1
Host: aloner-meteor.herokuapp.com
Content-Type: application/json

{
    'method': 'enroll',
    'token': <TOKEN>,
    '_id': <_ID>
}
```
### Response
```
{}
```
### Remarks
Parameter | Description
--- | ---
token | Firebase auth token
_id | event id