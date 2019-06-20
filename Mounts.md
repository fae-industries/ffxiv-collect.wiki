## Get Mount
```
GET https://collect.raelys.com/api/mounts/:id
```

#### Example

```
GET https://collect.raelys.com/api/mounts/1
```

```json
{
    "id": 1,
    "name": "Company Chocobo",
    "description": "Summon your Grand Company-issued battle chocobo.",
    "enhanced_description": "Born and bred in the city–state of Ishgard, the majority of company chocobos are geldings of the rouncey variety; however, massive destriers and miniature Belah'dian jennets are also raised to accommodate the builds of Roegadyn and\n\nLalafellin riders respectively.",
    "tooltip": "Chocobos are stout-\n\nhearted creatures, but\n\nthey have their limits.\n\n  - Mimigun",
    "flying": true,
    "movement": "Terrestrial",
    "seats": 1,
    "order": 0,
    "patch": "2.0",
    "item_id": null,
    "owned": "99%",
    "image": "https://collect.raelys.com/images/mounts/large/1.png",
    "icon": "https://collect.raelys.com/images/mounts/small/1.png",
    "sources": [
        {
            "type": "Quest",
            "text": "My Little Chocobo (Immortal Flames)",
            "related_type": "Quest",
            "related_id": 66238
        },
        {
            "type": "Quest",
            "text": "My Little Chocobo (Maelstrom)",
            "related_type": "Quest",
            "related_id": 66237
        },
        {
            "type": "Quest",
            "text": "My Little Chocobo (Twin Adder)",
            "related_type": "Quest",
            "related_id": 66236
        }
    ]
}
```

## Mount List
```
GET https://collect.raelys.com/api/mounts
```

## Mount Search
```
GET https://collect.raelys.com/api/mounts?name_en_cont=kamuy
```

#### Example

```json
{
    "query": {
        "name_en_cont": "kamuy",
        "limit": 10
    },
    "count": 8,
    "results": [ ... ]
}
```
