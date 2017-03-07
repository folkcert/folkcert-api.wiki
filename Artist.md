```
GET /artist
```
```
*HTTP 200 OK*
[
    {
        'id: 1,
        'name': 'Patricio Rey y sus Redonditos de Ricota',
        'picture': 'yogz789ern76r.png'
    },
    {
        'id: 2,
        'name': 'Soda Stereo',
        'picture': 'H73dixrn76r.png'
    },
]
```

***

```
POST /artist
{
    'name': 'Sumo',
    'picture': 'j5opdisd8w.png'
},
```
```
*HTTP 200 OK*
{
    'id': 3
    'name': 'Sumo',
    'picture': 'j5opdisd8w.png'
}
```
