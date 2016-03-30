Global Variables:

| id             | type   | valid values (if non-obvious) | purpose                                                        |
|----------------|--------|-------------------------------|----------------------------------------------------------------|
| cursor         | string | normal, disabled, hidden      | cursor mode (whether it should be shown, etc)                  |
| console        | bool   |                               | whether the console is open                                    |
| log_input      | bool   |                               | if true, all key presses and releases are logged to System.out |
| FPS            | int    | <400 even with vsync off      | the fps as calculated by the game loop, updated once/sec       |
| inventory_open | bool   |                               | if the player inventory should be open and displayed           |
| renderUI       | bool   || if false, no UI elements are rendered, just the 3d scene (and the console, if open)           |
| FOV            | float  |                               | field of view in degrees (easier to type in than radians)      |