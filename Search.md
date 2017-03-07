```
GET /search
```
```
*HTTP 200 OK*
{
    'concerts': {
        'count': 2,
        'data': [
            {},
            {}
        ]
    },
    'artists': {
        'count': 1,
        'data': [
            {}
        ]
    }
}
```

***

```
GET /search?filters[keyword]=racing
```
```
*HTTP 200 OK*
{
    'concerts': {
        'count': 1,
        'data': [
            {}
        ]
    },
    'artists': {
        'count': 0,
        'data': []
    }
}
```