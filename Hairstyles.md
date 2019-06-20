## Get Hairstyle
```
GET https://collect.raelys.com/api/hairstyles/:id
```

#### Example

```
GET https://collect.raelys.com/api/hairstyles/228
```

```json
{
    "id": 228,
    "name": "Eternal Bonding",
    "description": null,
    "patch": "2.4",
    "item_id": null,
    "owned": "19%",
    "icon": "https://collect.raelys.com/images/hairstyles/228.png",
    "sources": [
        {
            "type": "Quest",
            "text": "The Ties That Bind",
            "related_type": "Quest",
            "related_id": 67114
        }
    ]
}
```

## Hairstyle List
```
GET https://collect.raelys.com/api/hairstyles
```

## Hairstyle Search
```
GET https://collect.raelys.com/api/hairstyles?name_en_cont=scion
```

#### Example

```json
{
    "query": {
        "name_en_cont": "scion",
        "limit": 10
    },
    "count": 3,
    "results": [ ... ]
}
```
