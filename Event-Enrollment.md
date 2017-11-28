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
