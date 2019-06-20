## Get Title
```
GET https://collect.raelys.com/api/titles/:id
```

#### Example

```
GET `https://collect.raelys.com/api/titles/1`
```

```json
{
    "id": 1,
    "name": "…The Insatiable",
    "female_name": "…The Insatiable",
    "order": 1,
    "owned": "0%",
    "icon": "https://collect.raelys.com/images/achievements/136.png",
    "achievement": {
        "id": 136,
        "name": "Armed To The Teeth",
        "description": "Obtain Curtana, a Holy Shield, a pair of Sphairai, a Bravura, Gae Bolg, the Artemis Bow, Thyrus, a Stardust Rod, the Veil of Wiyu, and a copy of the Omnilex in the quest “A Relic Reborn.”",
        "points": 30,
        "order": 14,
        "patch": "2.0",
        "owned": "0%",
        "icon": "https://collect.raelys.com/images/achievements/2502.png",
        "category": {
            "id": 19,
            "name": "Items"
        },
        "type": {
            "id": 4,
            "name": "Items"
        }
    }
}
```

## Title List
```
GET https://collect.raelys.com/api/titles
```

## Title Search
```
GET https://collect.raelys.com/api/titles?name_en_cont=caster
```

#### Example

```json
{
    "query": {
        "name_en_cont": "caster",
        "limit": 10
    },
    "count": 5,
    "results": [ ... ]
}
```
