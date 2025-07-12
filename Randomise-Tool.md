The Randomise tool is used to randomise star data values. By default, its actions are applied to all stars in the galaxy, but it will only affect selected stars if a [selection](Select-Tool) has been made.

Use the appropriate `Randomise` button to apply an action.

### Locations
Offset randomly offsets star locations in the X and Y directions by an amount (in [units](Other-Information#units-and-ly)) between the minimum and maximum.

### Natural Resources
The action(s) assign(s) each star random natural resource values between the minimum and maximum provided. Changing the mode to `Split` and clicking `Randomise` will force the galaxy into split natural resources mode. The action will not force the galaxy into single natural resource mode if the action mode is set to `Single` and `Randomise` is clicked.

A [weighted distribution](#weighted-distribution) mode may be used.

### Infrastructure
The infrastructure actions assign each star random infrastructure values of the selected type between the minimum and maximum provided.


A [weighted distribution](#weighted-distribution) mode may be used.

### Terrain
The terrain actions apply the corresponding terrain type to a specified percentage of non-capital stars. Clicking the `Randomise All` button randomises all terrain at once.

### Weighted distribution
A weighted distribution allows you to change how a value (resources/infrastructure) is distributed in the galaxy.
* `Low Value Bias` - Determines how much the output is biased towards the minimum. A `Low Value Bias` of 0.5 has no effect, a value of more than 0.5 increases the proportion of low output values, and a value of less than 0.5 greatly increases the proportion of high output values.
* `Radius Weight` - Determines how much the distance to the specified center affects the distribution of output values. A positive value means the average output value decreases with distance, while a negative value has the opposite effect.
* `Center Type` - The point from which stars' radii are calculated.

The effective `Low Value Bias` in `Weighted Radius` at a certain point is calculated as follows:\
`Effective Low Value Bias = (Radius / Total Radius) * Radius Weight + Low Value Bias`

The `Total Radius` is the the radius of the action-affected star which is the most distant from the selected center point.

The exact formula for determining the output value for a specific star is provided below:\
`Output = Floor((Random ^ (ln(1 - Low Value Bias) / ln(0.5))) * (Maximum - Minimum + 1) + Minimum)`

`Random` is a random number between 0 (inclusive) and 1 (exclusive).
___
[< Transform Tool](Transform-Tool) | [How To Use](How-To-Use) | [JSON Tool >](JSON-Tool)