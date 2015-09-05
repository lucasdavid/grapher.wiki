Clients can control the amount of data that they receive using GET parameters `skip` and `limit`. That's specially convenient when they are running on fragile platforms or are connected by weak internet links.

```shell
curl http://localhost/department?skip=2&take=2
```

```http
content-type: application/json
date: Tue, 11 Aug 2015 01:48:47 GMT
server: Werkzeug/0.10.4 Python/3.4.3
content-length: 534

{
    "content": [
        {
            "_id": 9614,
            "name": "Computer Engineer"
        }
    ],
    "_meta": {
        "page": {
            "next": "http://localhost/department?skip=2&limit=1",
            "previous": "http://localhost/department?skip=0&limit=1",
            "current": "http://localhost/department?skip=1&limit=1",
            "total": 3,
            "count": 1,
            "limit": 1,
            "skip": 1
        },
        "projection": ["name", "_id"]
    }
}
```
