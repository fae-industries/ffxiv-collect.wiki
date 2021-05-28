## Get Field Records
```
GET https://ffxivcollect.com/api/records/:id
```

#### Example

```
GET https://ffxivcollect.com/api/records/1
```

```json
{
    "id": 1,
    "name": "Bajsaljen Ulgasch",
    "description": "Race: Hrothgar\nAge: 54\nBirthplace: Bozja\n\nA native of Bozja and leader of his people's resistance movement, Bajsaljen works to free his conquered nation from the tyranny of the Garlean Empire and reestablish the region as an independent state.\n\nIn his youth, Bajsaljen studied the medicinal sciences. His academic achievements saw him conscripted into the imperial army to serve as a medic, a career which in turn earned him the rights of citizenship. Such status allowed him the opportunity to marry and sire a child, but his happiness would be short-lived─while the Hrothgar was called away on campaign to suppress an uprising, his family perished in the now-infamous Bozja incident.\n\nA devastated Bajsaljen later deserted the Empire, fleeing his unit along with several comrades, and it was not long until their underground activities brought them into contact with the Resistance.\n\nDuring his time in the imperial army, he had not been one to dwell upon the cruelties of life. The events of the disaster, however, left him a changed man─few can match the hatred and bitterness he now feels towards his former masters.\n\nYet even so, Bajsaljen strives to master his emotions, for history has taught him that anger alone will not suffice to deliver his people the freedom they desire. Instead, he focuses his energies upon the newly reformed Gunnhildr's Blades and their sacred weapons, as he leads the fight to drive the IVth Imperial Legion from his beloved homeland.",
    "rarity": 1,
    "location": "Southern Front",
    "patch": "5.35",
    "linked_record_id": null,
    "owned": "86%",
    "image": "https://ffxivcollect.com/images/records/large/1.png",
    "icon": "https://ffxivcollect.com/images/records/small/1.png",
    "sources": [
        {
            "type": "Bozja",
            "text": "More Machine Now than Man",
            "related_type": null,
            "related_id": null
        }
    ]
}
```

## Field Records List
```
GET https://ffxivcollect.com/api/records
```

## Field Records Search
```
GET https://ffxivcollect.com/api/records?name_en_start=mikoto
```

#### Example

```json
{
    "query": {
        "name_en_start": "mikoto"
    },
    "count": 1,
    "results": [ ... ]
}
```
