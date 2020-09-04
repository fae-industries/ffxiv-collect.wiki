## Get Fashion Acessories
```
GET https://ffxivcollect.com/api/fashions/:id
```

#### Example

```
GET https://ffxivcollect.com/api/fashions/1
```

```json
{
    "id": 1,
    "name": "Parasol",
    "description": "The perfect accessory to protect you from the summer sun, spring showers, and birds seeking to relieve themselves. Use to acquire a parasol.",
    "order": 0,
    "patch": "5.21",
    "item_id": 30269,
    "owned": null,
    "image": "https://ffxivcollect.com/images/fashions/large/1.png",
    "icon": "https://ffxivcollect.com/images/fashions/small/1.png",
    "sources": [
        {
            "type": "Purchase",
            "text": "1,800 Skybuilders' Scrips",
            "related_type": null,
            "related_id": null
        }
    ]
}
```

## Fashion Acessories List
```
GET https://ffxivcollect.com/api/fashions
```

## Fashion Acessories Search
```
GET https://ffxivcollect.com/api/fashions?name_en_start=gold
```

#### Example

```json
{
    "query": {
        "name_en_start": "gold"
    },
    "count": 1,
    "results": [ ... ]
}
```
