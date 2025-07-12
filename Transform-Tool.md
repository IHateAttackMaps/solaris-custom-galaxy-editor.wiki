The Transform tool is used to transform - translate (move), rotate and/or scale - stars or their copies. By default, its actions are applied to all stars in the galaxy, but it will only transform selected stars if a [selection](Select-Tool) has been made. 

Use the appropriate `Apply` button to apply an action.

### Translate
Translate has two modes: `Move` and `Offset`. `Move` will move stars to a specific location, while `Offset` will add an offset to their locations. All moved stars will be moved by the same amount in both modes (e.g. if one star at `(x1, y1)` is moved by `(dx, dy)` to `(x2, y2)`, then all stars will also be moved by `(dx, dy)`). As such, the relative positions all moved stars remain identical before and after a translate action.

The second input for translate actions determines which point will be used as `(x1, y1)` while the third input determines the target position `(x2, y2)` in `Move` mode and `(dx, dy)` in `Offset` mode.

### Rotate
The pivot is the point around which stars will be rotated.

The angle has two modes: `deg` and `360°/N`. The value specifies the rotation angle (in `degrees` and `1/rotations` respectively). A positive angle results in a clockwise rotation.

While in `360°/N` mode, the `Repeat` button can be toggled. `Repeat` repeats the action N-1 times so as to complete a full rotation. If `Toggle copy` is disabled, this will result in a net rotation of 0, while with `Toggle copy` enabled it will result in N copies of the original set of stars at equal angles around the pivot.

### Scale
* `Scale X` - The scale factor in the X direction
* `Scale Y` - The scale factor in the Y direction

Scale actions are applied from the midpoint of the set of stars.

### Copying stars
All three Transform actions have a corresponding `Toggle copy` button. If `Toggle copy` is enabled, the actions will affect a copy of the set of stars instead. `Toggle copy carriers` determines if orbiting carriers should also be copied (note that carrier waypoints are not preserved).

___
[< Brush Tool](Brush-Tool) | [How To Use](How-To-Use) | [Randomise Tool >](Randomise-Tool)