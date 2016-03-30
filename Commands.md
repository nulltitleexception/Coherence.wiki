| Command | usage                    | effects                                            |
|---------|--------------------------|----------------------------------------------------|
| bind    | bind \<key> \<action>     | when \<key> is pressed \<action> will be performed |
| unbind  | unbind \<key>             | when pressed, \<key> will no longer do anything    |
| help    | help                      | display help                                       |
| ?       | ?                         | display help                                       |
| list    | list \<globals\|commands> | lists the argument                                 |

Expressions can also be entered, such as `FOV = 100` or more complex things like `cursor=inventory_open?disabled:FPS+7;FOV = FOV + 2`, which, if the inventory was open, would disable the cursor, and if the inventory was closed, would set the cursor to FPS + 7 (which is an invalid value, so it would cause an error), after that it would add 2 to `FOV`