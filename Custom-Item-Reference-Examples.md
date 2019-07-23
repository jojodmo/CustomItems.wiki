# General Info

**KEEP IN MIND — This item is just to show you how to configure certain options if you're confused. This item won't actually load, as a lot of the things in it don't make sense!**

For a list of what's required and what's not, check out the Custom Item Reference here:
https://github.com/jojodmo/CustomItems/wiki/Custom-Item-Reference

**Potion Example**

```yml
type: "NIGHT_VISION"
time: 20
strength: 1
particles: true
ambient: true
showIcon: true
```

# Custom Item Reference Example

REMEMBER — This item is just to show you how to configure certain options if you're confused. It won't actually load!

```yml
#in myCustomItem.yml:
name: "My Custom Item"
category: "miscellaneous"

version: 1
forceUpdate: false

item:
  material: "material:DIAMOND_PICKAXE"
  textureID: 2

  attributes:
    mainHand:
      attackDamage:
        amount: 20
    offHand:
      attackSpeed:
        amount: 10
        operator: "1"
      maxHealth:
        amount: 10
        operator: "2"

  displayName: "&eMy Custom Item"
  lore:
    - "Lore Line 1"
    - "&cLore Line 2"
    - "&dLore Line 3"
  enchantments:
    "minecraft:SILK_TOUCH": 1
    "minecraft:DIG_SPEED": 4
  color: "00AAFF"
  headUsername: "jojodmo"

  durability: 500
  itemDamage: 100
  damageable: true

  glows: true

  hideDurability: false
  hideDurabilityBar: false
  hideEnchantments: true
  hideAttributes: false
  hideFlags: false

armor:
  strength: 10
  blastResistance: 2

block:
block:
  texture:
    textureID: 3

  doPhysics: true

  exp: 10
  doFortuneDrops: true
  doSilkTouchDrops: true
  drops:
    "minecraft:DIAMOND": 10
    "myCustomGemItemID": 2
  generation:
    -
      method: "ore"
      worlds:
        - "world"
        - "myOtherWorld"
      biomes:
        - "JUNGLE"
        - "JUNGLE_EDGE"
        - "JUNGLE_HILLS"
        - "MODIFIED_JUNGLE"
        - "MODIFIED_JUNGLE_EDGE"
      continueChance: 0.4
      generationChance: 0.3
      amountPerChunk: 12
      minY: 8
      maxY: 32
    -
      method: "replace"
      worlds:
        - "world_the_nether"
      blockTypes:
        - "minecraft:NETHERRACK"
      chance: 1.0
      amountPerChunk: -1
      minY: 0
      maxY: 255

info:
  description: "This is my Custom Item!"
  usage: "This item is completely useless, and won't actually load!"
  making: null
  obtaining: "You need to craft this item!"
  relatedItems:
    - "minecraft:DIAMOND_PICKAXE"
    - "myOtherCustomItemID"

recipes:
  -
    shaped: true
    shape:
      - "aaa"
      - "xbx"
      - "xbx"
    items:
      -
        item: "material:EMERALD"
        amount: 1
        key: 'a'
      -
        item: "material:BLAZE_ROD"
        amount: 2
        key: 'b'
    resultAmount: 1
    prefixPermissions: true
    permission: "myCustomItem"
    noPermissionMessage: "You need the permission customitems.recipe.myCustomItem"
  -
    shaped: false
    items:
      -
        item: "minecraft:DIAMOND_PICKAXE"
        amount: 3
      -
        item: "minecraft:EMERALD"
        amount: 4

canBeUsedGenerically: false
canBePlaced: false 

consumable: false
shootable: false
enchantable: true

handlers: (see "Handlers and Actions" page)
  rightClickBlock:
    -
      action: sendMessage
      message: "You right clicked some type of block. You are in {player.location.world}, and you clicked a block at the location {location.x}, {location.y}, {location.z}"
  leftClickBlock:
    -
      ifTypes:
        - "minecraft:DIAMOND_BLOCK"
        - "minecraft:GOLD_BLOCK"
      ifHasPermission: "hitBroadcast"
      ifStatementCombine: "OR"
      action: consoleRunCommand
      command: "say {player} Just hit a block! Either they have the permission customitems.action.hitBroadcast OR they hit a diamond/gold block"
    -
      ifSneaking: true
      cooldown: 200
      ifGamemode: "CREATIVE"
      action: runActions
      actions:
        -
          tickDelay: 10
          action: runSkript
          actionIDs:
            - "skriptIdA"
            - "skriptIdB"
        -
          probability: 0.2
          runInterval: 2
          action: givePlayerItem
          type: "minecraft:DIAMOND"
          amount: 4
```