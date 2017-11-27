## API
```
/api/events
```

## Fetching event data
This api allows developers to fetch event data from Firestore.

### Request
```
{
    method: dump
}
```

### Response
```
[
    {
        _id    // _id of document
    }
]
```

### Sample

Request
```
{
    'method': 'dump'
}
```
Response
```
[
    {
        '_id': 'CVDJvIBSB1CxopxivX34'
    }
]
```

## Querying for specific event
This api allows developers to fetch specific event data from Firestore.

### Request
```
{
    method: query
}
```

### Response
```
[
    {
        owner,    // owner uid
        description,    // description text
        _id    // _id of document
    }
]
```

### Sample

Request
```
{
    'method': 'query'
}
```
Response
```
[
    {
        'owner': '2ftp6lEIvaOdLQo1O238VNwO6yC2',
        'description': 'Test Event',
        '_id': 'CVDJvIBSB1CxopxivX34'
    }
]
```
