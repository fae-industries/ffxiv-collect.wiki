## Get Achievement
```
GET https://ffxivcollect.com/api/achievements/:id
```

#### Example

```
GET https://ffxivcollect.com/api/achievements/1
```

```json
{
    "id": 1,
    "name": "To Crush Your Enemies I",
    "description": "Defeat 100 enemies.",
    "points": 5,
    "order": 1,
    "patch": "2.0",
    "owned": "99%",
    "icon": "https://ffxivcollect.com/images/achievements/2565.png",
    "category": {
        "id": 1,
        "name": "Battle"
    },
    "type": {
        "id": 1,
        "name": "Battle"
    }
}
```

## Achievement List
```
GET https://ffxivcollect.com/api/achievements
```

## Achievement Search
```
GET https://ffxivcollect.com/api/achievements?name_en_cont=tankless
```

#### Example

```json
{
    "query": {
        "name_en_cont": "tankless",
        "limit": 10
    },
    "count": 6,
    "results": [ ... ]
}
```

## Note

Achievements is by far the bulkiest endpoint this API has for offer. Chances are, you really don't need to retrieve ALL of the achievement data at once. Please consider at least separating your queries by achievement type:

```
GET https://ffxivcollect.com/api/achievements?category_type_name_en_eq=Battle
```