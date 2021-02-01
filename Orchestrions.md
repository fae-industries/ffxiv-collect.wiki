## Get Orchestrion
```
GET https://ffxivcollect.com/api/orchestrions/:id
```

#### Example

```
GET https://ffxivcollect.com/api/orchestrions/1
```

```json
{
    "id": 1,
    "name": "A Cold Wind",
    "description": "Available for MGP exchange at the Gold Saucer.",
    "patch": "3.25",
    "item_id": null,
    "owned": "57%",
    "number": "002",
    "icon": "https://ffxivcollect.com/images/orchestrion.png",
    "category": {
        "id": 6,
        "name": "Others"
    }
}
```

## Orchestrion List
```
GET https://ffxivcollect.com/api/orchestrions
```

## Orchestrion Search
```
GET https://ffxivcollect.com/api/orchestrions?name_en_eq=Oblivion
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
