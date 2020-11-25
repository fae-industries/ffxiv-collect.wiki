## Get Character

Retrieve a character's collection data by their Lodestone character ID. This data will be unavailable if the character is not being tracked, or if it is set to private. Triple Triad data is provided by the character's verified user if they have a public [Another Triple Triad Tracker](https://triad.raelys.com/) account.

```
GET https://ffxivcollect.com/api/characters/:id
```

#### Example

```
GET https://ffxivcollect.com/api/characters/7660136
```

```json
{
    "id": 7660136,
    "name": "Raelys Skyborn",
    "server": "Behemoth",
    "portrait": "https://img2.finalfantasyxiv.com/f/b5c5262d6b815323429226b5c40ba9c2_be20385e18333edb329d4574f364a1f0fl0_640x873.jpg?1593042831",
    "avatar": "https://img2.finalfantasyxiv.com/f/b5c5262d6b815323429226b5c40ba9c2_be20385e18333edb329d4574f364a1f0fc0_96x96.jpg?1593042831",
    "last_parsed": "2020-06-25T00:16:42.000Z",
    "verified": true,
    "achievements": {
        "count": 1358,
        "total": 2535,
        "points": 11805,
        "points_total": 23095,
        "public": true
    },
    "mounts": {
        "count": 102,
        "total": 170
    },
    "minions": {
        "count": 286,
        "total": 368
    },
    "orchestrions": {
        "count": 313,
        "total": 380
    },
    "emotes": {
        "count": 65,
        "total": 91
    },
    "bardings": {
        "count": 33,
        "total": 75
    },
    "hairstyles": {
        "count": 11,
        "total": 21
    },
    "armoires": {
        "count": 0,
        "total": 474
    },
    "spells": {
        "count": 80,
        "total": 80
    },
    "triad": {
        "count": 293,
        "total": 293
    }
}
```

### Get Character with IDs
If you would like to see the individual IDs for each of a character's collections, you can pass the optional `ids` parameter.

```
GET https://ffxivcollect.com/api/characters/7660136?ids=1
```

## Get Character by Discord User ID

Retrieves the collection data for the character currently selected by the given Discord user. This data will be unavailable if the user has no character selected, or if their currently selected character is set to private. This is intended to serve as a handy redirect for applications that do not want to keep track of a user's character ID. If you have the character ID available to you, please use the [Get Character](#get-character) endpoint.

```
GET https://ffxivcollect.com/api/users/:id
```

#### Example

```
GET https://ffxivcollect.com/api/users/123217741707476995
```