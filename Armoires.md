## Get Armoire
```
GET https://ffxivcollect.com/api/armoires/:id
```

#### Example

```
GET https://ffxivcollect.com/api/armoires/1
```

```json
{
    "id": 1,
    "name": "Gallant Coronet",
    "order": 1001,
    "patch": "2.0",
    "owned": "14%",
    "icon": "https://ffxivcollect.com/images/armoire/1.png",
    "category": {
        "id": 1,
        "name": "Artifact Armor"
    },
    "sources": [
        {
            "type": "Quest",
            "text": "Poisoned Hearts",
            "related_type": "Quest",
            "related_id": 66594
        }
    ]
}
```

## Armoire List
```
GET https://ffxivcollect.com/api/armoires
```

## Armoire Search
```
GET https://ffxivcollect.com/api/armoires?name_en_cont=lucian
```

#### Example

```json
{
    "query": {
        "name_en_cont": "lucian",
        "limit": 10
    },
    "count": 4,
    "results": [ ... ]
}
```
