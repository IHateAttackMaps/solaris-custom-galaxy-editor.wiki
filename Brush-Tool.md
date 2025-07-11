The Brush tool is used to create new stars or delete existing ones.

### Brush settings
* `Brush Shape` - The shape of the brush
* `Brush Radius` - The radius (in `ly`) of the brush
* `Star Amount` - The number of stars that will be created per click

### Creating stars
Clicking the primary mouse button on the map will create the selected number of stars within the brush area. The stars' locations are uniformly random.

### Deleting stars
Clicking the secondary mouse button on the map will delete all stars within the brush area (with the exception of clicking directly over a star when the snap target mode is set to `Auto`, in which case only that star will be deleted). You may also toggle the state button (`Creating`/`Deleting`) to invert the function of the mouse buttons (useful for touchscreen devices).

## Snap
The snap functionality of the Brush tool allows you to create stars at precise positions relative to other stars.

### Snap settings
* `Snap Target` - The star around which the brush will be snapped
* `Snap Radius` - The radius (in `ly`) at which the brush will be snapped
* `Snap Steps` - The number of points the brush will be snapped to
* `Snap Offset` - The offset (in `degrees`) of the points to which the brush will be snapped to

By default, the first snap point is directly to the right (+x) of the target star. A positive offset moves the snap points in a clockwise direction. 

### Selecting the snap target
If the snap target mode is set to `Auto`, you can select the snap target by clicking on the target star. Clicking on a different star will change the snap target.

If the snap target mode is set to `Manual`, you must enter the star ID of the star you want to snap to.

You cannot use snap functionality while the snap target mode is set to `None`.

### Using snap
There are three snap modes:
* `Off` - No snap
* `Radius` - Snap to radius only
* `Radius & Angle` - Snap to both radius and specific angles

You can switch between snap modes by clicking the snap mode button (`Off`/`Radius`/`Radius & Angle`) or by holding the `<shift>` or `<control>` keys for `Radius` and `Radius & Angle` modes respectively.
___
[< Players Tool](Players-Tool) | [How To Use](How-To-Use) | [Transform Tool >](Transform-Tool)