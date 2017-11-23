## API
```
/api/broadcast
```

## Subscribe to broadcast messages
Subscribe to topic 'broadcast' on Firebase Cloud Messaging.

## Receiving messages
This api allows clients to receive broadcast messages starting from a timestamp.

### Request
```
{
    createdAt    // lower bound timestamp of message dump, exclusive
}
```

### Response (Array)
```
{
    _id,    // document id
    text,    // message text
    createdAt,    // message timestamp
    user: {
        _id    // user id
    }
}
```

### Sample

Request
```
{
   'createdAt': '1511423183'
}
```
Response
```
[
    {
        '_id': 'Qz6BCn4VjK7Sw0Ji4Aux',
        'text': 'hi',
        'createdAt': '1511423187',
        'user': {
            'uid': '2ftp6lEIvaOdLQo1O238VNwO6yC2'
        }
    },
    {
        '_id': 'k9KALNxAmNwg9CH0iCRl',
        'text': 'hello',
        'createdAt': '1511423195',
        'user': {
            'uid': '2ftp6lEIvaOdLQo1O238VNwO6yC2'
        }
    }
]
```

## Sending messages
This api allows clients to send messages.

### Request
```
{
    token,    // client authentication token
    text    // message text
}
```

### Response
```
{}
```

### Sample

Request
```
{
    'token': 'eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJleHAiOjE1MTQwMTg3ODQsInYiOjAsImQiOnsidWlkIjoia2F0byJ9LCJpYXQiOjE1MTE0MjY3ODR9.DZxlwyJ7aJguvpoFN9wtFsAfGWADHR5haL4vVEKgIKg'
    'text': 'hello'
}
```
Response
```
{}
```
