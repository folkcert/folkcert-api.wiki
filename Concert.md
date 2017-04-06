```
GET /concert
```
```
*HTTP 200 OK*
[
    {
        "id": 3,
        "name": "En vivo Racing 1998",
        "description": "Los Redondos En vivo Racing Club",
        "date": "1998-12-19T00:00:00+1300",
        "location": "Estadio Racing Club de Avellaneda, Argentina",
        "genre": {
            "id": 1,
            "name": "Rock",
            "logo": "fa-music"
        },
        "artist": {
            "id": 1,
            "name": "Patricio Rey y sus Redonditos de Ricota",
            "picture": "http://seeklogo.com/images/P/patricio-rey-logo-3048C74D38-seeklogo.com.gif",
            "relatedNames": "redondos"
        },
        "links": [
            {
                "id": 2,
                "linkCode": "PzhEUOpkRD4",
                "linkType": {
                    "id": 1,
                    "name": "Youtube",
                    "logo": "fa-youtube",
                    "baseUrl": "https://www.youtube.com/watch?v="
                }
            }
        ]
    },
    {
        "id": 4,
        "name": "En vivo Huracan 1994",
        "description": "Los Redondos En vivo Huracan",
        "date": "1994-01-01T00:00:00+1300",
        "location": "Estadio Huracan de Parque Patricios, Argentina",
        "genre": {
            "id": 1,
            "name": "Rock",
            "logo": "fa-music"
        },
        "artist": {
            "id": 1,
            "name": "Patricio Rey y sus Redonditos de Ricota",
            "picture": "http://seeklogo.com/images/P/patricio-rey-logo-3048C74D38-seeklogo.com.gif",
            "relatedNames": "redondos"
        },
        "links": [
            {
                "id": 1,
                "linkCode": "Misjc2JMKKY",
                "linkType": {
                    "id": 1,
                    "name": "Youtube",
                    "logo": "fa-youtube",
                    "baseUrl": "https://www.youtube.com/watch?v="
                }
            }
        ]
    },
    {
        "id": 15,
        "name": "En Vivo Lanus 1992",
        "description": "Los Redondos en vivo, estadio Lanus 1992",
        "date": "1992-01-01T00:00:00+1300",
        "location": "Microestadio Lanus",
        "genre": {
            "id": 1,
            "name": "Rock",
            "logo": "fa-music"
        },
        "artist": {
            "id": 1,
            "name": "Patricio Rey y sus Redonditos de Ricota",
            "picture": "http://seeklogo.com/images/P/patricio-rey-logo-3048C74D38-seeklogo.com.gif",
            "relatedNames": "redondos"
        },
        "links": [
            {
                "id": 16,
                "linkCode": "cfBsf2bTRX8",
                "linkType": {
                    "id": 1,
                    "name": "Youtube",
                    "logo": "fa-youtube",
                    "baseUrl": "https://www.youtube.com/watch?v="
                }
            }
        ]
    }
]
```

***

```
```
GET /concert?filters[artist]=1
```
```
*HTTP 200 OK*
[
    {
        "id": 3,
        "name": "En vivo Racing 1998",
        "description": "Los Redondos En vivo Racing Club",
        "date": "1998-12-19T00:00:00+1300",
        "location": "Estadio Racing Club de Avellaneda, Argentina",
        "genre": {
            "id": 1,
            "name": "Rock",
            "logo": "fa-music"
        },
        "artist": {
            "id": 1,
            "name": "Patricio Rey y sus Redonditos de Ricota",
            "picture": "http://seeklogo.com/images/P/patricio-rey-logo-3048C74D38-seeklogo.com.gif",
            "relatedNames": "redondos"
        },
        "links": [
            {
                "id": 2,
                "linkCode": "PzhEUOpkRD4",
                "linkType": {
                    "id": 1,
                    "name": "Youtube",
                    "logo": "fa-youtube",
                    "baseUrl": "https://www.youtube.com/watch?v="
                }
            }
        ]
    },
    {
        "id": 4,
        "name": "En vivo Huracan 1994",
        "description": "Los Redondos En vivo Huracan",
        "date": "1994-01-01T00:00:00+1300",
        "location": "Estadio Huracan de Parque Patricios, Argentina",
        "genre": {
            "id": 1,
            "name": "Rock",
            "logo": "fa-music"
        },
        "artist": {
            "id": 1,
            "name": "Patricio Rey y sus Redonditos de Ricota",
            "picture": "http://seeklogo.com/images/P/patricio-rey-logo-3048C74D38-seeklogo.com.gif",
            "relatedNames": "redondos"
        },
        "links": [
            {
                "id": 1,
                "linkCode": "Misjc2JMKKY",
                "linkType": {
                    "id": 1,
                    "name": "Youtube",
                    "logo": "fa-youtube",
                    "baseUrl": "https://www.youtube.com/watch?v="
                }
            }
        ]
    },
    {
        "id": 15,
        "name": "En Vivo Lanus 1992",
        "description": "Los Redondos en vivo, estadio Lanus 1992",
        "date": "1992-01-01T00:00:00+1300",
        "location": "Microestadio Lanus",
        "genre": {
            "id": 1,
            "name": "Rock",
            "logo": "fa-music"
        },
        "artist": {
            "id": 1,
            "name": "Patricio Rey y sus Redonditos de Ricota",
            "picture": "http://seeklogo.com/images/P/patricio-rey-logo-3048C74D38-seeklogo.com.gif",
            "relatedNames": "redondos"
        },
        "links": [
            {
                "id": 16,
                "linkCode": "cfBsf2bTRX8",
                "linkType": {
                    "id": 1,
                    "name": "Youtube",
                    "logo": "fa-youtube",
                    "baseUrl": "https://www.youtube.com/watch?v="
                }
            }
        ]
    }
]
```

***

```
GET /concert/1
```
```
*HTTP 200 OK*
[
    {
        "id": 3,
        "name": "En vivo Racing 1998",
        "description": "Los Redondos En vivo Racing Club",
        "date": "1998-12-19T00:00:00+1300",
        "location": "Estadio Racing Club de Avellaneda, Argentina",
        "genre": {
            "id": 1,
            "name": "Rock",
            "logo": "fa-music"
        },
        "artist": {
            "id": 1,
            "name": "Patricio Rey y sus Redonditos de Ricota",
            "picture": "http://seeklogo.com/images/P/patricio-rey-logo-3048C74D38-seeklogo.com.gif",
            "relatedNames": "redondos"
        },
        "links": [
            {
                "id": 2,
                "linkCode": "PzhEUOpkRD4",
                "linkType": {
                    "id": 1,
                    "name": "Youtube",
                    "logo": "fa-youtube",
                    "baseUrl": "https://www.youtube.com/watch?v="
                }
            }
        ]
    }
]
```

***

```
POST /concert
{
    "name": "En Vivo Lanus 1992",
    "description": "Los Redondos en vivo, estadio Lanus 1992",
    "location": "Microestadio Lanus",
    "date": "1992-01-01",
    "artist": {
        "id": 1
    },
    "genre": {
        "id": 1
    },
    "links": [
        {
            "linkCode": "cfBsf2bTRX8",
            "linkType": {
                "id": 1
            }
        }
    ]
}
```
```
*HTTP 200 OK*
{
    "id" : 2,
    "name" : "En vivo Huracan",
    "description": "Los Redondos en vivo, estadio Huracan 1994",
    "location": "Estadio Tomas Duco",
    "date": "1994-12-17",
    "artist": {
        "id: 1,
        "name": "Patricio Rey y sus Redonditos de Ricota",
        "relatedNames": "Redondos",
        "picture": "yogz789ern76r.png"
    },
    "genre": {
        "id": 1,
        "name": "Rock",
        "logo": "rock.png"
    },
    "links": [
        {
            "id": 2,
            "linkCode" "Misjc2JMKKY",
            "linkType": {
                "id": 1,
                "name": "YouTube",
                "logo": "fa-youtube",
                "baseUrl": "https://www.youtube.com/watch?v="
            }
        }
    ]
}
```

***

```
DELETE /concert/2
```
```
*HTTP 200 OK*
{
    "id" : null,
    "name" : "En vivo Huracan",
    "description": "Los Redondos en vivo, estadio Huracan 1994",
    "location": "Estadio Tomas Duco",
    "date": "1994-12-17",
    "artist": {
        "id: 1,
        "name": "Patricio Rey y sus Redonditos de Ricota",
        "relatedNames": "Redondos",
        "picture": "yogz789ern76r.png"
    },
    "genre": {
        "id": 1,
        "name": "Rock",
        "logo": "rock.png"
    },
    "links": [
        {
            "id": 2,
            "linkCode" "Misjc2JMKKY",
            "linkType": {
                "id": 1,
                "name": "YouTube",
                "logo": "fa-youtube",
                "baseUrl": "https://www.youtube.com/watch?v="
            }
        }
    ]
}
```