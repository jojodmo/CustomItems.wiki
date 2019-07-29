# Using CustomItems with Skript

***

To use CustomItems with Skript, use the action `runSkript` in your item yml file, and provide the parameter `actionID(s)`. This ID will be used to run your Skript code.

Then, in your Skript file, use on CustomItems handle, and then replace the default action id "putYourActionIDHere".

You can use %target% to get the target entity of the action, if there is one, and %targetplayer% to get the target player, if there is one.

You can also use %player% to get the player, and %block% to get the block, if there is one.

Additionally, you can check if an item is a custom item using Skript. Just use `%item% is a custom item with the id "myCustomItemID"` or `%item% is not a custom item with the id "myCustomItemID"`. For example, you could run something only if the player's tool is a CustomItem with the id "myCustomItem"

```skript
if the player's tool is a Custom Item with the id "magicStick":
```

You could also check if a block is a custom block!

```skript
if the block is a Custom Item with the id "myBlock":
```

## Example Skript File
```skript
on CustomItems handle:
    if the action id is "myActionID":
       # You can use %player%, %block%, %target%, and %targetPlayer%
        broadcast "%player% just hit %target%"

        # Only run if the player's tool is the custom item with the id "magicStick"
        if the player's tool is a CustomItem with the id "magicStick":
           broadcast "%player% is holding a magicStick!"

           # Only run this if the player hit a block with the id "myBlock"
           if the block is a CustomItem with the id "myBlock":
             broadcast "%player% just hit a custom myBlock with a magicStick!"
```

You could also check if 