Welcome to the shcMiniMod wiki!

![Build exe with Pyinstaller](https://github.com/patel-nikhil/shcMiniMod/workflows/Build%20exe%20with%20Pyinstaller/badge.svg?branch=master)

Compatible with SHC v1.41-E, only English version confirmed but should work with other versions and both Steam and non-Steam installs.

The config can be generated manually, or you can use the dedicated webpage for this repository to create one: https://patel-nikhil.github.io/shcMiniMod

Example config:

```json
{
    "buildings": {
        "Hovel": {
            "cost": [
                "7",
                "0",
                "0",
                "0",
                "0"
            ],
            "health": "101"
        },
        "House": {
            "cost": [
                "7",
                "0",
                "0",
                "0",
                "0"
            ],
            "health": "101"
        }
    },
    "units": {
        "Peasant": {
            "health": "2501",
            "meleeDamageVs": {
                "Peasant": "3",
                "Burning man": "3",
                "Woodcutter": "100"
            }
        },
        "Woodcutter": {
            "arrowDamage": "15001",
            "xbowDamage": "15001",
            "stoneDamage": "5001",
            "meleeDamageVs": {
                "Peasant": "3"
            }
        }
    },
    "other": [
        {
            "description": "random address list of values from old version",
            "address": "0x1c2838",
            "size": 4,
            "value": [
                10,
                10,
                10,
                10,
                10
            ]
        }
    ]
}
```

