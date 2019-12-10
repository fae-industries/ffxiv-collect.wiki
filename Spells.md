## Get Spell
```
GET https://ffxivcollect.com/api/spells/:id
```

#### Example

```
GET https://ffxivcollect.com/api/spells/1
```

```json
{
    "id": 1,
    "name": "Snort",
    "description": "Typhon's signature technique produces gale-force winds by propelling concentrated air through the nostrils─though mages recreate the gust externally, for the sake of nasal integrity. In addition to buffeting foes backward, it appears to have a detrimental effect on its target's mental state.",
    "tooltip": "Deals a 20-yalm knockback to all enemies in a cone before you.",
    "order": 25,
    "rank": 4,
    "patch": "4.5",
    "owned": null,
    "icon": "http://localhost:3000/images/spells/1.png",
    "type": {
        "id": 1,
        "name": "Magic"
    },
    "aspect": {
        "id": 1,
        "name": "Wind"
    },
    "sources": [
        {
            "type": "Other",
            "text": "Typhon / The Dragon’s Neck",
            "related_type": null,
            "related_id": null
        }
    ]
}
```

## Spell List
```
GET https://ffxivcollect.com/api/spells
```

## Spell Search
```
GET https://ffxivcollect.com/api/spells?name_en_cont=voice
```

#### Example

```json
{
    "query": {
        "name_en_cont": "voice"
    },
    "count": 2,
    "results": [ ... ]
}
```
