## Get Orchestrion
```
GET https://collect.raelys.com/api/orchestrions/:id
```

#### Example

```
GET https://collect.raelys.com/api/orchestrions/1
```

```json
{
    "id": 1,
    "name": "A Cold Wind",
    "description": "Available for MGP exchange at the Gold Saucer.",
    "patch": "3.25",
    "item_id": null,
    "owned": "28%",
    "number": "002",
    "icon": "https://collect.raelys.com/images/orchestrion.png"
}
```

## Orchestrion List
```
GET https://collect.raelys.com/api/orchestrions
```

## Orchestrion Search
```
GET https://collect.raelys.com/api/orchestrions?name_en_eq=Oblivion
```

#### Example

```json
{
    "query": {
        "name_en_eq": "Oblivion",
        "limit": 10
    },
    "count": 1,
    "results": [ ... ]
}
```
