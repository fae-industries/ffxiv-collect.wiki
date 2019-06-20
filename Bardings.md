## Get Barding
```
GET https://collect.raelys.com/api/bardings/:id
```

#### Example

```
GET https://collect.raelys.com/api/bardings/1
```

```json
{
    "id": 1,
    "name": "Lominsan Saddle",
    "patch": "2.0",
    "item_id": null,
    "owned": "21%",
    "icon": "https://collect.raelys.com/images/bardings/1.png",
    "sources": [
        {
            "type": "Other",
            "text": "Maelstrom Grand Company",
            "related_type": null,
            "related_id": null
        }
    ]
}
```

## Barding List
```
GET https://collect.raelys.com/api/bardings
```

## Barding Search
```
GET https://collect.raelys.com/api/bardings?name_en_cont=gridanian
```

#### Example

```json
{
    "query": {
        "name_en_cont": "gridanian",
        "limit": 10
    },
    "count": 4,
    "results": [ ... ]
}
```
