| Action   | effect          |
|----------|-----------------|
| FORWARD  | move forward    |
| BACKWARD | move backward   |
| LEFT     | move left       |
| RIGHT    | move right      |
| JUMP     | make jump       |
| SPRINT   | make sprint     |
| PICKUP   | pick up an item |

If the action instead starts with `~`, the remainder of the action will be evaluated as a command.  For example: `bind V ~VSYNC=!VSYNC` would make the `V` key toggle vsync on and off each time it is pressed.

Another example is that the default inventory key, `TAB`, is bound to:
`~inventory_open=!inventory_open;inventory_open?cursor=normal:cursor=disabled`
which toggles the inventory and then sets the cursor state accordingly.