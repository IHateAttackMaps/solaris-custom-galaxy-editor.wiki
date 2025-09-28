The JSON tool is used for importing and exporting galaxies in JSON format.

### Loading from JSON
To load a galaxy from JSON, paste the JSON text into the text box and click the `Load from JSON` button.

The JSON tool supports multiple JSON structures as input. They are described below along with valid example JSON strings. The description provides one example object in each array.

### `editor_this` 
`editor_this` is the default JSON structure used by the editor. This is the same structure it will output when `Generate JSON` is clicked.

Structure:
```json
{
    "players": [
        {
            "id": "Example Player",
            "homeStarId": "Example Star",
            "technologies": {
                "scanning": 1,
                "hyperspace": 1,
                "terraforming": 1,
                "experimentation": 1,
                "weapons": 1,
                "banking": 1,
                "manufacturing": 1,
                "specialists": 1
            },
            "credits": 500,
            "creditsSpecialists": 5
        }
    ],
    "stars": [
        {
            "id": "Example Star",
            "location": {
                "x": -5.18,
                "y": 10
            },
            "playerId": "Example Player",
            "homeStar": true,
            "warpGate": false,
            "isNebula": false,
            "isAsteroidField": false,
            "isBinaryStar": false,
            "isBlackHole": false,
            "isPulsar": true,
            "wormHoleToStarId": null,
            "specialistId": null,
            "specialistExpireTick": null,
            "naturalResources": {
                "economy": 25,
                "industry": 25,
                "science": 25
            },
            "shipsActual": 3,
            "infrastructure": {
                "economy": 0,
                "industry": 0,
                "science": 0
            }
        }
    ],
    "carriers": [
        {
            "id": "Example Carrier",
            "orbiting": "Example Star",
            "playerId": "Example Player",
            "ships": 1,
            "specialistId": 3,
            "specialistExpireTick": null,
            "isGift": false,
            "waypoints": [
                {
                    "source": "Example Star",
                    "destination": "Example Star",
                    "action": "collect",
                    "actionShips": 3
                }
            ],
            "waypointsLooped": false
        }
    ],
    "teams": [
        {
            "id": "Example Team",
            "players": [
                "Example Player"
            ]
        }
    ]
}
```

### `solaris_game`
`solaris_game` is the JSON structure that is provided by the Solaris API (see [here](https://github.com/solaris-games/solaris/blob/458dd32d162c1d8182a48af30eb61b458dadf52e/server/services/types/Game.ts)). Only a subset of the structure is used and shown.

```json
{
    "galaxy": {
        "players": [
            {
                "_id": "Example Player",
                "homeStarId": "Example Star",
                "technologies": {
                    "scanning": 1,
                    "hyperspace": 1,
                    "terraforming": 1,
                    "experimentation": 1,
                    "weapons": 1,
                    "banking": 1,
                    "manufacturing": 1,
                    "specialists": 1
                },
                "credits": 500,
                "creditsSpecialists": 5
            }
        ],
        "stars": [
            {
                "_id": "Example Star",
                "location": {
                    "x": -5.18,
                    "y": 10
                },
                "ownedByPlayerId": "Example Player",
                "homeStar": true,
                "warpGate": false,
                "isNebula": false,
                "isAsteroidField": false,
                "isBinaryStar": false,
                "isBlackHole": false,
                "isPulsar": true,
                "wormHoleToStarId": null,
                "specialistId": null,
                "specialistExpireTick": null,
                "naturalResources": {
                    "economy": 25,
                    "industry": 25,
                    "science": 25
                },
                "ships": 3,
                "infrastructure": {
                    "economy": 0,
                    "industry": 0,
                    "science": 0
                }
            }
        ],
        "carriers": [
            {
                "_id": "Example Carrier",
                "orbiting": "Example Star",
                "ownedByPlayerId": "Example Player",
                "ships": 1,
                "specialistId": 3,
                "specialistExpireTick": null,
                "isGift": false,
                "waypoints": [
                    {
                        "source": "Example Star",
                        "destination": "Example Star",
                        "action": "collect",
                        "actionShips": 3
                    }
                ],
                "waypointsLooped": false
            }
        ],
        "teams": [
            {
                "_id": "Example Team",
                "players": [
                    "Example Player"
                ]
            }
        ]
    }
}
```

### `editor_kurtzmusch`
`editor_kurtzmusch` is the JSON structure used by Kurtzmusch's galaxy editor (see [here](https://github.com/Kurtzmusch/solaris-galaxy-editor/blob/master/src/editor.js)).

```json
{
    "stars": [
        {
            "id": 0,
            "location": {
                "x": -5.18,
                "y": 10
            },
            "playerId": 0,
            "homeStar": true,
            "warpGate": false,
            "isNebula": false,
            "isAsteroidField": false,
            "isBinaryStar": false,
            "isBlackHole": false,
            "isPulsar": true,
            "wormHoleToStarId": null,
            "specialistId": null,
            "naturalResources": {
                "economy": 25,
                "industry": 25,
                "science": 25
            }
        }
    ]
}
```

### `star_array`
`star_array` is a simple structure that only contains stars.

```json
[
    {
        "id": "Example Star",
        "location": {
            "x": -5.18,
            "y": 10
          },
        "playerId": "Example Player",
        "homeStar": true,
        "warpGate": false,
        "isNebula": false,
        "isAsteroidField": false,
        "isBinaryStar": false,
        "isBlackHole": false,
        "isPulsar": true,
        "wormHoleToStarId": null,
        "specialistId": null,
        "specialistExpireTick": null,
        "naturalResources": {
            "economy": 25,
            "industry": 25,
            "science": 25
        },
        "shipsActual": 3,
        "infrastructure": {
            "economy": 0,
            "industry": 0,
            "science": 0
        }
    }
]
```

### `location_array`
`location_array` is a simple structure that only contains star locations.

```json
[
    {
        "x": -5.18,
        "y": 10
    }
]
```

### Generating JSON
To generate the galaxy JSON string, click the `Generate JSON` button.
___
[< Randomise Tool](Randomise-Tool) | [How To Use](How-To-Use) | [Generate Tool >](Generate-Tool)