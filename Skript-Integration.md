# Using CustomItems with Skript

***
**Make sure you have the skript plugin on your server**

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


Here's an example of the item "magicStick", which will run the below Skript file when a player right-clicks a block with it!

## Example item file
```yml
# in magicStick.yml
name: Magic Stick
item:
  material: "minecraft:STICK"
handlers:
  rightClickBlock:
    actions:
      -
        action: runSkript
        actionIDs:
          - "myActionID"
```

Now, when a player right-clicks a block with the magicStick item, `on CustomItems handle` in Skript will run. The actionID we used is "myActionID", so we can check if we have the correct action ID using `if the action id is "myActionID"`:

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

## Template item file
The template below for 1 level turns lava in to cobblestone and also turns water in to ice.
```yml
# in transmute_staff.yml
name: transmute_staff
item:
  material: BLAZE_ROD
  textureID: 25
  displayName: '&dTransmute Staff'
  lore:
  - '&7A magical item that harnesses the power of the &8Your XP&r&7.'
  - '&7Item Use : Turns lava in to cobblestone for 1 level.'
  - '&7Item Use 2 : Turns water in to ice for 1 level.'
canBeUsedGenerically: false
canBePlaced: false
enchantable: false
glows: false
consumable: false
recpies:
-
  shaped: true
  shape:
    - cac
    - xbx
    - xbx
  items:
    -
      item: minecraft:WATER_BUCKET
      amount: 1
      key: a
    -
      item: minecraft:BLAZE_ROD
      amount: 1
      key: b
    -
      item: minecraft:LAVA_BUCKET
      amount: 1
      key: c
handlers:
  rightClick:
    actions:
      -
        action: runSkript
        actionIDs:
          - "waterlava"
      -
        action: playerPlaySound
        sound: entity.experience_orb.pickup
```
## Template Script file to go with template file
File in plugins\Skript\scripts
```yml
# in waterlava.sk
on CustomItems handle:
    if the action id is "waterlava":
        if target block is water:
            if player's level is higher or equal to 1:
                remove 1 from player's level
                set target block to ice			
        if target block is lava:
            if player's level is higher or equal to 1:
                remove 1 from player's level
                set target block to cobblestone
```