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
    method: query,
    _id    // event id
}
```

### Response
```
{
    owner,    // owner uid
    description,    // description text
    location,    // location text
    time: {
        start,    // start time
        end    // end time
    },
    quota,    // total quota
    enrollment: [
        {
            uid,    // uid of enrolled user
            confirmed,    // user has joined event
            approved    // user approved by event owner
        }
    ]
    _id    // _id of document
}
```

### Sample

Request
```
{
    method: 'query',
    _id    // event id
}
```
Response
```
{
    "owner": "vhGIVxsPDEQvY9qP0mGUrK0q9Zn1",
    "description": "Test Event",
    "location": "HKUST Library",
    "time": {
        "end": 1511928000000,
        "start":1511949600000
    },
    "quota": 5
    "enrollment": [
        {
            "uid": "vhGIVxsPDEQvY9qP0mGUrK0q9Zn1",
            "confirmed": true,
            "approved": true
        }
    ]
    "_id":"CVDJvIBSB1CxopxivX34"
}
```

## Fetching event data based on category
This api allows developers to fetch event data based on category.

### Request
```
{
    method: 'category',
    category    // event category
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
    'method': 'category',
    'category': 'sport'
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