The Generate tool allows you to generate a galaxy using certain algorithms (generators).

### Generators
The generator determines the overall structure and shape of the generated galaxy. Multiple algorithms are available, which correspond to the `Galaxy Type` setting found in the game creation screen in Solaris:
* `Circular`
* `Circular Balanced`
* `Doughnut`
* `Irregular`
* `Spiral`

### Generation settings
* `Galaxy Seed` - The seed for the generation algorithm. Running the algorithm multiple times with the same seed will result in an identically shaped galaxy if no other settings are changed. Not all generators use a seed.
* `Player Count` - The number of players to generate a galaxy for. If `Generate Players` is enabled, this is the number of players that will be generated.
* `Stars per Player` - The number of stars generated for each player. The total number of stars is equal to `Stars per Player * Player Count`.
* `Generate Players` - Whether to generate players.
* `Starting Stars` - The number of stars each player starts with. Some generators require this setting even if `Generate Players` is disabled.
* `Initial Hyperspace Range` - The initial hyperspace range of the generated players. Some generators require this setting even if `Generate Players` is disabled.

### Advanced mode
Toggling the tool mode to `Advanced` will allow for the modification of certain parameters used by the selected generator. While this allows for greater customisation, modifying these values may break the editor by causing unhandled errors or infinite loops.

### Additional information
When a new galaxy is generated using the Generate tool, the existing galaxy is overwritten. Players and teams are overwritten if and only if `Generate Players` is enabled.

Generated stars' properties are the same as those created by the [Brush tool](Brush-Tool).

Generated players start with 0 ships and 0 carriers.
___
[< JSON Tool](JSON-Tool) | [How To Use](How-To-Use) | [Ruler Tool >](Ruler-Tool)