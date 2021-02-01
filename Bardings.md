## Get Barding
```
GET https://ffxivcollect.com/api/bardings/:id
```

#### Example

```
GET https://ffxivcollect.com/api/bardings/1
```

```json
{
    "id": 1,
    "name": "Lominsan Saddle",
    "order": 1,
    "patch": "2.0",
    "item_id": null,
    "owned": "56%",
    "icon": "https://ffxivcollect.com/images/bardings/1.png",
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
GET https://ffxivcollect.com/api/bardings
```

## Barding Search
```
GET https://ffxivcollect.com/api/bardings?name_en_cont=gridanian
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
