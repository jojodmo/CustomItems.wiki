*This page could use a huge boost in formatting appeal — including making sure readers know which parameters are required. All of this info is available on the SpigotMC website at [spigotmc.org/resources/CustomItems.63848/](https://www.spigotmc.org/resources/.63848/) under "Spoiler: item yml file Quick Reference". — it just needs to be formatted for here*

**IMPORTANT** *Everything here should be formatted like the handlers reference is formatted under "Spoiler: Quick-start guide to adding custom items", like this:*

**sendMessage(s)**<br>
sends the player message(s)<br>
**requires either message or messages**<br>
message — string — the message to send the player<br>
messages — string list — the list of message to send the player<br>
prefix — optional boolean — whether or not prefix the message(s) with the string given in the config.yml — default : true

Or, if you have a better way of formatting, that works too!

List of handlers:
[rightClicks](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#rightClicks) •
[rightClickAir](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#rightClickAir) •
[rightClickBlock](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#rightClickBlock) •
[leftClicks](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#leftClicks) •
[leftClickAir](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#leftClickAir) •
[leftClickBlock](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#leftClickBlock) •
[drop](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#drop) •
[itemPickup](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#itemPickup) •
[itemBreak](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#itemBreak) •
[itemDamage](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#itemDamage) •
[hitMob](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#hitMob) •
[hitPlayer](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#hitPlayer) •
[rightClickPlayer](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#rightClickPlayer) •
[mine](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#mine) •
[projectileShoot](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#projectileShoot) •
[projectileHitMob](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#projectileHitMob) •
[projectileHitPlayer](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#projectileHitPlayer) •
[projectileHitBlock](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#projectileHitBlock) •
[consume](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#consume) •
[bowShoot](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#bowShoot) •
[blockBreak](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#blockBreak) •
[blockPlace](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#blockPlace) •
[blockHit](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#blockHit) •
[blockInteract](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#blockInteract) •
[blockStep](https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions#blockStep)

# Start of unformatted info

# Handlers

The handler is what should happen for your actions to run. For example, we could use the handler `rightClickAir` to run actions when a player right-clicks air

```yaml
handlers:
  rightClickAir: # when a player right-clicks air with this item
    actions: # run these actions 
      -
        action: # ...
        # the rest of action 1 ...
      -
        action: # ...
        # the rest of action 2 ...
```

### rightClicks
When a player right-clicks air or a block with this item. The actions in this handler will happen BEFORE the actions in rightClickAir and rightClickBlock

### rightClickAir
When a player right-clicks air with this item

### rightClickBlock
When a player right-clicks a block with this item

### leftClicks
When a player left-clicks air or a block with this item. The actions in this handler will happen BEFORE the actions in leftClickAir and leftClickBlock

### leftClickAir
When a player hits air with this item

### leftClickBlock
When a player hits a block with this item

### drop
When a player drops this item

### itemPickup
When a player picks up this item

### itemBreak
When this item breaks after after used

### itemDamage
When this item is damaged by being used



### hitMob
When a player hits a mob with this item

### hitPlayer
When a player hits a player with this item

### rightClickPlayer
When a player right clicks another player with this item

### mine
When a player mines a block with this item

### projectileShoot
When a player shoots this projectile

### projectileHitMob
When this projectile hits a mob

### projectileHitPlayer
When this projectile hits a player

### projectileHitBlock
When this projectile hits a block

### consume
When a player eats this item

### bowShoot
When this bow is shot



### blockBreak
When a player breaks this block

### blockPlace
When a player places this block

### blockHit
When a player hits this block

### blockInteract
When a player interacts with this block (right-clicks it)

### blockStep
When a player steps onto this block (called only when they switch to a new block)

# Conditions

Conditions are optional. For each action, you can add one or more conditions. The action will only run if your conditions are satisfied.

For example, let's make it so that when a player right-clicks air with this item (the handler `rightClickAir`), the first action will run only if they right-clicked a **diamond block** or **gold block**, and the second action will run only if they have the permission "customitems.action.superPlayer" 

```yaml
handlers:
  rightClickAir: # when a player right-clicks air with this item
    actions: # run these actions 
      -
        ifBlockTypes: # if the block type is a diamond block or a gold block
          - "minecraft:DIAMOND_BLOCK"
          - "minecraft:GOLD_BLOCK"
        action: # ...
        # ... the rest of action 1 ...
      -
        ifHasPerission: "superPlayer" # if the player has the permission customitems.action.superPlayer
        action: # ...
        # ... the rest action 2 ...
```


### ifBlockType
**Alias: ifBlockTypes**<br>
**string or string list** — if the block type is (one of)

### ifHasPermission
**string** — if the player has the permission. Automatically prefixed with "customitems.action." For example, "useMyItem" will require the permission "customitems.action.useMyItem"

### ifNotHasPermission
**string** — if the player doesn't have the permission. Automatically prefixed like *ifHasPermission*



### ifHasPermissionRaw
**string** — if the player has the permission, not prefixed



### ifNotHasPermissionRaw
**string** — if the player doesn't have the permission, not prefixed



### ifItemInHand
**Alias: ifItemsInHand**<br>
**string or string list** — if the item in the player's hand is (one of)

### ifItemInOffHand
**Alias: ifItemsInOffHand**<br>
**string or string list** — if the item in the player's off hand is (one of)


### ifWearingFullSet
**string or string list** - if the player is wearing a full set of this armor category


### ifPlayerHeadIs
**string or string list** — if the player is wearing this on their head — set this to "nothing" to require the player wears nothing in this slot

### ifPlayerChestIs
**string or string list** — if the player is wearing this on their chest — set this to "nothing" to require the player wears nothing in this slot

### ifPlayerLegsAre
**string or string list** — if the player is wearing this on their legs — set this to "nothing" to require the player wears nothing in this slot

### ifPlayerFeetAre
**string or string list** — if the player is wearing this on their feet — set this to "nothing" to require the player wears nothing in this slot


### ifItemEnchants
**map of enchantments** — if the item in the player's hand has the given enchantments. Formatted like this:

```yml
ifItemEnchants:
  # Only run if the item has the fortune enchantment at a level ABOVE 1
  "minecraft:FORTUNE": "> 1"

  # AND Only run if the item has a silk touch enchantment at a level LESS THAN OR EQUAL TO 2
  "minecraft:SILK_TOUCH": "<= 2"

  # AND Only run if the item has a sharpness enchantment at level 0 (doesn't have the enchantment)
  "minecraft:SHARPNESS": "= 0"
```

### ifTargetDistance
**string** — if the player is this distance away from the target. You can use the same operators like in **ifItemEnchants**, like

```yml
ifTargetDistance: "< 5" # less than five blocks away
```

### ifPlayerHealth
**string** — if the player has this amount of health, measured in HALF-HEARTS (20 is the normal max health). You can use the same operators like in **ifItemEnchants**, like

```yml
ifPlayerHealth: ">= 8" # at least 8 half-hearts (4 hearts)
```

### ifPlayerFoodLevel
**string** — if the player has this food-level, measured in HALVES (20 is the normal max food level). You can use the same operators like in ** ifPlayerHealth**, like

```yml
ifPlayerFoodLevel: "< 20" # less than 20 half-hunger (anything less than the normal full hunger bar)
```

### ifTargetHealth
**string** — if the target has this health, measured in HALF-HEARTS (20 is the normal max health). You can use the same operators like in ** ifPlayerHealth**


### ifTargetFoodLevel
**string** — if the player has this food-level, measured in HALVES (20 is the normal max food level). You can use the same operators like in **ifPlayerFoodLevel**


### ifPlayerHasItem
**Alias: ifPlayerHasItems**<br>
**string or string list** — if the player has (one of these) this items in their inventory

### ifTargetHasItem
**Alias: ifTargetHasItems**<br>
**string or string list** — if the target has (one of these) this items in their inventory


### ifTargetHeadIs
**string or string list** — if the target entity is wearing this on their head — set this to "nothing" to require the target entity wears nothing in this slot

### ifTargetChestIs
**string or string list** — if the target entity is wearing this on their chest — set this to "nothing" to require the target entity wears nothing in this slot

### ifTargetLegsAre
**string or string list** — if the target entity is wearing this on their legs — set this to "nothing" to require the target entity wears nothing in this slot

### ifTargetFeetAre
**string or string list** — if the target entity is wearing this on their feet — set this to "nothing" to require the target entity wears nothing in this slot


### ifTargetType
**Alias: ifTargetTypes**<br>
**string or string list** — if the target's entity type is (one of)

### ifNotTargetType
**Alias: ifNotTargetTypes**<br>
**string or string list** — if the target's entity type is not (one of)

### ifSneaking
**true/false** — if the player is sneaking

### ifSwimming
**true/false** — if the player is swimming

### ifGliding
**true/false** — if the player is gliding (with an elytra, for example)

### ifFlying
**true/false** — if the player is flying (flying in creative or with a /fly command, for example)

### ifGamemode
**Alias: ifGamemodes**<br>
**string or string list** — if the player's Game Mode is (one of)

### ifWorld
**Alias: ifWorlds**<br>
**string or string list** — if the player's current world is (one of)

### ifInRegion
**Alias: ifInRegions**<br>
**string or string list** — if the player is currently in (one of) the World Guard Regions

### ifNotInRegion
**Alias: ifNotInRegion**<br>
**string or string list** — if the player is not currently in (one of) the World Guard Regions

## Special Conditions

### ifStatementCombine
**SPECIAL PARAMETER**<br>
**string** — How the if statements should be combined. "**AND**" to make sure all conditions are satisfied, or "**OR**" to run as long as one or more of the conditions is satisfied, no matter whether or not the other conditions are satisfied.

You can also use "**XOR**" to run the action only if exactly one statement is true — if multiple are true, or none are true, the action will not run with "**XOR**".

Default is "**AND**"


### invertIfResult
**SPECIAL PARAMETER**<br>
**boolean (true/false)** — Inverts the result of your if statements. If your action would normally not run, and you set this to true, your action will run. If your action normally would run, and you set this to true, your action will not run.

Default is **false**

# Actions and Parameters
**__underlined__ parameters are __required__**


- **sendMessage(s)** *Send message(s) to the player*. __message(s)__ — string(s), prefix — boolean (default true)
- **playerRunCommand(s)** *Force the player to run command(s)*. __command(s)__ — string(s)
- **consoleRunCommand(s)***Force the console to run command(s).* __command(s)__ — string(s)
- **destroyItemUsed***Destroy the item in the player's hand.* amount — integer (default 1, use -1 to remove all items of the same type)
- **damageItemUsed** *Damage the item in the player's hand.* amount — integer (default 1)
- **repairItemUsed** Repair the item in the player's hand. amount - integer (default 1)

- **placeBlock***Place a block on the clicked block. *__type__ — string

- **setBlockType***Set the clicked block to type. *__type__ — string

You can also specify a radius in `setBlockType`, to set all blocks in that radius to __type__. Just set `xRadius`, `yRadius`, and/or `zRadius`:

```yml
ifBlockType: "minecraft:DIRT"
action: setBlockType
type: "minecraft:GRASS"

xRadius: 5
yRadius: 1
zRadius: 5
```

- **setDrops***Set the items to drop. *__item(s)__ — string(s)
- **givePlayerItem** *Give the player the specified item. *__type__ — string, amount — integer (default 1)
- **playerRemoveItem** *Remove the specified item from the player's inventory. *__type__ — string, amount — integer (default all items)
- **giveTargetItem** *Give the target the specified item. *__type__ — string, amount — integer (default 1)
- **targetRemoveItem** *Remove the specified item from the target's inventory. *__type__ — string, amount — integer (default all items)
- **cancel** *Cancel what just happened. *(no parameters)
- **uncancel** *Uncancel what just happened. *(no parameter)
- **addFood** *Adds food to the player*. __amount__ — integer


- **setFood** *Sets the food of the player.* __amount__ — integer
- **addSaturation** *Adds saturation to the player*. __amount__ — integer
- **setSaturation** *Sets the saturation of the player*. __amount__ — integer
- **addHealth** *Adds health to the player in half-hearts. *__amount__ — integer
- **setHealth** *Sets the health of the player in half-hearts.* __amount__ — integer
- **damagePlayer** *Damages the player in half-hearts. *__amount__ — integer
- **addFireTicks** *Adds to the number of ticks the player is on fire.* __ticks__ — integer
- **setFireTicks** *Sets the number of ticks the player is on fire.* __ticks__ — integer
- **extinguishPlayer** *Extinguishes the player* (no parameters)
- **teleportPlayer** *Teleport the player. *__world__ — string, __locationX__ — decimal, __locationY__ — decimal, __locationZ__ — decimal, function — string ("set" or "add" to the player's location. Default is "set"), bringToSurface — boolean (default false)
- **playerAddEffect(s)** *Add potion effects to the player. *__effect(s)__ — potion(s) see referencing potions above
- **playerRemoveEffect(s)** *Remove the potion effects from the player. *__effect(s)__ — string(s)
- **playerClearEffects** *Remove all potion effects from the player.* (no parameters)
- **targetAddHealth** *Adds health to the target in half-hearts. *__amount__ — integer
- **targetSetHealth** *Sets the health of the target in half-hearts. *__amount__ — integer
- **damageTarget** *Damages the target in half-hearts.* __amount__ — integer
- **killTarget** *Kills the target.* (no parameters)
- **despawnTarget** *Despawns the target.* (no parameters)
- **targetAddFireTicks** *Adds to the number of ticks the target is on fire.* __ticks__ — integer
- **targetSetFireTicks** *Sets the number of ticks the target is on fire.* __ticks__ — integer
- **extinguishTarget** *Extinguishes the target* (no parameters)
- **teleportTarget** *Teleport the target.* __world__ — string, __locationX__ — decimal, __locationY__ — decimal, __locationZ__ — decimal, function — string ("set" or "add" to the target's location. Default is "set"), bringToSurface — boolean (default false)
- **targetAddEffect(s)** *Add potion effects to the target.* __effect(s)__ — potion(s) see referencing potions above
- **targetRemoveEffect(s)** *Remove the potion effects from the target.* __effect(s)__ — string(s)
- **targetClearEffects** *Remove all potion effects from the target*. (no parameters)
- **println** *Print something to the console, useful for debugging.* __message(s)__ - string(s)
- **none***runs no action.* (no parameter)
- **runActions***Special action that runs more actions. *__actions__ — action list
- **runDrupi** Special action that calls a Drupi event with the specified ID.*__actionID(s)__ — the id(s) of the actions to run in the drupi script. Listen for onCustomItemsHandle and check event.getActionID()
- **runSkript(s)***Special action that runs Skript code with the specified ID*. __actionID(s)__ — the id(s) of the actions to run in the Skript files

****Special Action Parameters****
**Valid for every action**

- ****probability******** — decimal between 0.0 and 1.0 (default 1.0) — the probability that this action will run. For example, set this to 0.7 to have your action run 70% of the time, and not run the other 30% of the time.
- **tickDelay —**number (default 0) — the number of ticks the to wait before running the action (there are 20 ticks in one second). For example, set this to 10 to make the action wait half a second before running
- **runInterval****** — number (default 1) — number of times to do nothing before running this action. For example, set this to 2 to make the action run every other time, and set it to 10 to make the action run every 10th time.
- **cooldown** — number (default 0) - the number of ticks to wait before allowing the same player to run the action again. For example, set this to 10 to give the action a half a second cooldown. Set this to -1 to make it so the player can only run the action once per server restart.

- **elseActions** — formatted like "actions", run if the conditions (the "if..." conditions) aren't met
- **notRunIntervalActions** — formatted like "actions", run if the run interval isn't met
- **notProbabilityActions** — formatted like "actions", run if the probability isn't met

# Message and Command Placeholders
In messages and commands, the following things are placeholders that are automatically replaced.

**{player}** is replaced with the player's name

**{player.health}** is replaced with the player's health. On the normal health scale, this will be "20.0" at its max. With full health, "{player.health / 2} hearts" would turn into "10 hearts"

**{block.location.world}, {block.location.x}, {block.location.y}, {block.location.z}** are respectively replaced with the world, x component, y component, and z component of the clicked block's location

**{block.type}** is replaced with the block's type, or the custom item ID if the block is a custom block

**{player.location.world}, {player.location.x}, {player.location.y}, {player.location.z}** are respectively replaced with the world, x component, y component, and z component of the player's location

**{target.location.world}, {target.location.x}, {target.location.y}, {target.location.z}** are respectively replaced with the world, x component, y component, and z component of the target's location

**{cui.action.id}** — for advanced users only — is replaced by a unique number identifier for the action.

This also works in the actions "teleportPlayer" and "teleportTarget":

```yml
action: teleportPlayer

# It's important to put the quotation marks
# around the placeholders
world: "{target.location.world}"
locationX: "{target.location.x}"
locationY: "{target.location.y}"
locationZ: "{target.location.z}"
``` 

You can also do math in all of the number placeholders like `{player.location.x}` and `{target.location.x}`! Just use one of `+ - * /`, like this:

```yml
action: sendMessages
messages:
  - "Hey there, {player}!"
  - "Your y position is {player.location.y}!"
  - "If we add five to that, we get {player.location.y + 5}!"
  - "If we multiply it by two, we get {player.location.y * 2}"
  - "If we divide by three, we get {player.location.y / 3}!"
```

Additionally, you can round numbers using the `round <decimal points>` operator:

If the player's x location were 712.572, then `{player.location.x round 0}` would be 713, `{player.location.x round 1}` would be 712.6, and `{player.location.x round 2}` would be 712.57

### Notes
** skullOwner only works if the item is a player head
**** runInterval is evaluated AFTER probability. Also, the current interval resets on server restarts (for now)

</center>