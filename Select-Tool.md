The Select tool is used for making selections and manipulating them. Only stars are included in a selection, though carriers in orbit will also be affected during move/copy actions.

### Adding stars to the selection
You can add stars to the selection by either holding the primary mouse button and dragging (all stars within the bounding box will be added once the button is released) or by individually clicking on them. This also works on touchscreen devices.

### Removing stars from the selection
You can remove stars from the selection via the same methods described above, but using the secondary mouse button instead. You can also change the state  (`Adding`/`Removing`/`Paused`) to `Removing` in order to invert the function of the mouse buttons.

You can remove all stars from the selection using the `Clear` button.

### Filtering the selection
The `Filter` button allows you to filter the selection. Clicking this button opens the Filter Selection submenu, which allows you to select all stars that match a certain set of conditions. Use the `Add Condition` button to add a new condition, then select the property you wish to check and its target value. Multiple conditions can be chained together using an operator:
* `AND` - True if both conditions are true
* `OR` - True if at least one condition is true
* `XOR` - True only if exactly one condition is true

Any condition can also be inverted by clicking the `Invert condition` button. Inverted conditions return the opposite value (*true* if they are false, *false* if they are true).

You can delete conditions by clicking the `Delete condition` button.

You can choose to filter from all stars or only selected stars using `Filter from:` (`All Stars`/`Selected Stars`).

### Moving and zooming the screen
Due to the way the Select tool functions, you can only move and/or zoom the screen while the state is set to `Paused`. You can change the state by clicking the state button (`Adding`/`Removing`/`Paused`). Alternatively, the keyboard shortcut `.` will toggle the pause state when pressed.

## Manipulating the selection
The Select tool allows for both direct and indirect manipulation of the selected stars, as closing the tool will not clear the selection.

When one or more stars are added to the selection, new buttons will appear in the menu. Each of these will allow you to perform specific actions with the selected stars:
* `Delete selected` - Deletes all selected stars
* `Randomise selected` - Opens the [Randomise tool](Randomise-Tool)
* `Transform selected` - Opens the [Transform tool](Transform-Tool)

If there are no in-flight carriers to/from any of the selected stars, the [`Move selected`](#move-selected) button will also be available.

### Move Selected
When the `Move selected` button is clicked, the Select tool enters the Move Selected mode. While in this mode, the selection becomes a movable object on the map. You can also rotate it by dragging the rotate icon. The original selection is still visible while in this mode.

You can use the Move Selected mode to copy a selection as well by clicking the `Toggle copy` button. `Toggle copy carriers` determines if orbiting carriers should also be copied (note that carrier waypoints are not preserved).

To confirm the movement of the selection (or its copy), click the `Confirm` button.

Clicking the `Cancel` button will return you to the regular Select mode.
___
[< How To Use](How-To-Use) | [Players Tool >](Players-Tool)