```
GET /link-type
```
```
*HTTP 200 OK*
[
    {
        "id": 1,
        "name": "Youtube",
        "logo": "fa-youtube",
        "baseUrl": "https://www.youtube.com/watch?v="
    }
]
```

***

```
POST /link-type
{
    "name": "Vimeo",
    "logo": "fa-vimeo",
    "baseUrl": "https://vimeo.com/"
}
```
```
*HTTP 200 OK*
{
    "id": 2,
    "name": "Vimeo",
    "logo": "fa-vimeo",
    "baseUrl": "https://vimeo.com/"
}
```

***

```
DELETE /link-type/2
```
```
*HTTP 200 OK*
{
    "id": null,
    "name": "Vimeo",
    "logo": "fa-vimeo",
    "baseUrl": "https://vimeo.com/"
}
```