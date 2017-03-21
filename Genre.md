```
GET /genre
```
```
*HTTP 200 OK*
[
    {
        "id": 1,
        "name": "Rock",
        "logo": "fa-music"
    }
]
```

***

```
POST /genre
{
    "name": "Pop",
    "logo": "fa-music"
}
```
```
*HTTP 200 OK*
{
    "id": 2,
    "name": "Pop",
    "logo": "fa-music"
}
```

***

```
DELETE /genre/2
```
```
*HTTP 200 OK*
{
    "id": null,
    "name": "Pop",
    "logo": "fa-music"
}
```