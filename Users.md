## Get User

Retrieve a user's collection data by their Discord user ID. This data will be unavailable if the user has not registered an account. It will return collection data for all of a user's public, verified characters. Triple Triad data is provided if the user has a public [Another Triple Triad Tracker](https://triad.raelys.com/) account.

```
GET https://collect.raelys.com/api/users/:id
```

#### Example

```
GET https://collect.raelys.com/api/users/123217741707476995
```

```json
{
    "characters": [
        {
            "id": 7660136,
            "name": "Raelys Skyborn",
            "server": "Behemoth",
            "portrait": "https://img2.finalfantasyxiv.com/f/b5c5262d6b815323429226b5c40ba9c2_be20385e18333edb329d4574f364a1f0fl0_640x873.jpg",
            "avatar": "https://img2.finalfantasyxiv.com/f/b5c5262d6b815323429226b5c40ba9c2_be20385e18333edb329d4574f364a1f0fc0_96x96.jpg",
            "last_parsed": "2019-06-20T14:58:27.000Z",
            "verified": true,
            "achievements": {
                "count": 1167,
                "total": 2180,
                "points": 10120,
                "points_total": 19985,
                "public": true
            },
            "mounts": {
                "count": 87,
                "total": 140
            },
            "minions": {
                "count": 246,
                "total": 317
            },
            "orchestrions": {
                "count": 254,
                "total": 306
            },
            "emotes": {
                "count": 58,
                "total": 81
            },
            "bardings": {
                "count": 26,
                "total": 67
            },
            "hairstyles": {
                "count": 8,
                "total": 18
            },
            "armoires": {
                "count": 0,
                "total": 426
            },
            "triad": {
                "count": 252,
                "total": 252
            }
        }
    ]
}
```
