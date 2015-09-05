Clients can project responses from `SchematicResources` using the GET parameter `fields`, reducing considerably the responses' sizes.

```shell
curl http://localhost/department?fields=id
```

```http
content-type: 'application/json'
date: 'Tue, 11 Aug 2015 01:50:57 GMT
server: Werkzeug/0.10.4 Python/3.4.3
content-length: 479

{
    "content": [
        {"_id": 9613},
        {"_id": 9614},
        {"_id": 9615}
    ],
    "_meta": {
        "page": {
            "next": null,
            "previous": null,
            "current": "http://localhost/department?fields=_id",
            "total": 3,
            "count": 3,
            "limit": 3,
            "skip": 0
        },
        "projection": ["_id"]
    }
}
```
