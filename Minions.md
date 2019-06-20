## Get Minion
```
GET https://collect.raelys.com/api/minions/:id
```

#### Example

```
GET https://collect.raelys.com/api/minions/1
```

```json
{
    "id": 1,
    "name": "Cherry Bomb",
    "description": "Summon your cherry bomb minion─a miniature recreation of a voidsent bomb, created via the thaumaturgical rendering of umbrally charged aetherial energy. Guaranteed never to self-destruct, or your gil back.",
    "enhanced_description": "To maintain the white-hot temperatures within their cores, bombs will feed upon almost any combustible material, including wood, charcoal, ceruleum, fire crystals, and even dragon peppers.",
    "tooltip": "Brilliant bombs─\n\nbreathtaking,\n\nbeautiful, brilliant!\n\n  - Acolyte Ba Go",
    "patch": "2.0",
    "item_id": 6003,
    "behavior": {
        "id": 2,
        "name": "Independent"
    },
    "race": {
        "id": 2,
        "name": "Monster"
    },
    "image": "https://collect.raelys.com/images/minions/large/1.png",
    "icon": "https://collect.raelys.com/images/minions/small/1.png",
    "owned": "80%",
    "sources": [
        {
            "type": "Purchase",
            "text": "Minion Trader - The Gold Saucer - 2,400 Gil",
            "related_type": null,
            "related_id": null
        }
    ],
    "verminion": {
        "cost": 10,
        "attack": 30,
        "defense": 40,
        "hp": 390,
        "speed": 2,
        "area_attack": false,
        "skill": "Self-destruct",
        "skill_description": "Delivers an attack with a potency of 300 to all enemies within range. The action party is immediately withdrawn from the playing field after execution.",
        "skill_angle": 360,
        "skill_cost": 30,
        "eye": true,
        "gate": false,
        "shield": true,
        "skill_type": {
            "id": 1,
            "name": "Damage"
        }
    }
}
```

## Minion List
```
GET https://collect.raelys.com/api/minions
```

## Minion Search
```
GET https://collect.raelys.com/api/minions?name_en_cont=wind-up
```

#### Example

```json
{
    "query": {
        "name_en_cont": "wind-up",
        "limit": 10
    },
    "count": 10,
    "results": [ ... ]
}
```
