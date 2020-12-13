Welcome to the shcMiniMod wiki!

![Build exe with Pyinstaller](https://github.com/patel-nikhil/shcMiniMod/workflows/Build%20exe%20with%20Pyinstaller/badge.svg?branch=master)

Latest build can be found ![here](https://github.com/patel-nikhil/shcMiniMod/actions?query=workflow%3A%22Build+exe+with+Pyinstaller%22), just follow the link, click on latest passing run, and scroll to bottom to retrieve the build.

Compatible with SHC v1.41-E, should work with other languages and both Steam and non-Steam installs.

- To install place the exe in a subfolder of your SHC installation
- To uninstall run the exe with commandline argument 'uninstall' (ie. `./shcMiniMod.exe uninstall`)

- The config to install can be generated manually, or you can use the dedicated webpage for this repository to create one: https://patel-nikhil.github.io/shcMiniMod
- Make sure the configuration file is named `config.json`
- A file for uninstallation will be created when you install. It will be called `uninstall.json`. This is required to uninstall the shcMiniMod so do not delete it - it will be automatically updated and deleted by the shcMiniMod as needed when you run the program.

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

