## Get Emote
```
GET https://collect.raelys.com/api/emotes/:id
```

#### Example

```
GET https://collect.raelys.com/api/emotes/59
```

```json
{
    "id": 59,
    "name": "Imperial Salute",
    "command": "/imperialsalute",
    "patch": "2.0",
    "item_id": null,
    "owned": "34%",
    "icon": "https://collect.raelys.com/images/emotes/59.png",
    "category": {
        "id": 1,
        "name": "General"
    },
    "sources": [
        {
            "type": "Quest",
            "text": "Acting The Part",
            "related_type": "Quest",
            "related_id": 66538
        }
    ]
}
```

## Emote List
```
GET https://collect.raelys.com/api/emotes
```

## Emote Search
```
GET https://collect.raelys.com/api/emotes?name_en_cont=ranger
```

#### Example

```json
{
    "query": {
        "name_en_cont": "ranger",
        "limit": 10
    },
    "count": 6,
    "results": [ ... ]
}
```
