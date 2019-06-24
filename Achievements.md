## Get Achievement
```
GET https://collect.raelys.com/api/achievements/:id
```

#### Example

```
GET https://collect.raelys.com/api/achievements/1
```

```json
{
    "id": 1,
    "name": "To Crush Your Enemies I",
    "description": "Defeat 100 enemies.",
    "points": 5,
    "order": 1,
    "patch": "2.0",
    "owned": "100%",
    "icon": "https://collect.raelys.com/images/achievements/262.png",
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
GET https://collect.raelys.com/api/achievements
```

## Achievement Search
```
GET https://collect.raelys.com/api/achievements?name_en_cont=tankless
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
GET https://collect.raelys.com/api/achievements?category_type_name_en_eq=Battle
```