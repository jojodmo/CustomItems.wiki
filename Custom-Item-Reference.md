# General Info

Everything in **[brackets] is required**. Everything in *(parentheses) is optional*.

Just incase you don't know, A string is something in quotes "like this", and a list can be made using `-`'s, so a list of strings is

```yml
myList:
  - "item 1"
  - "item 2"
```

**Reference Lists**<br>
[Minecraft Item List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)<br>
[Minecraft Entity Type List](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)<br>
[Minecraft Potion Type List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html)<br>
[Minecraft Enchantment List](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/enchantments/Enchantment.html)<br>
[Minecraft Biome List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html)

**Referencing Items**
For custom items, use the custom item's unique id (yml file name). For Minecraft items, use the Minecraft item name (preferably prefixed with "minecraft:")

**Referencing Colors**
On any "color" attribute, you can provide a six-character hexadecimal color code like "00AAFF" or "E41517". Google "hex color code picker".

**Referencing Enchantments**
To reference enchantments, set create a key in the YAML file with the enchantment's name, and set it to the level of the enchantment. This also works with custom enchantments from other plugins:

```yml
enchantments:
  # Unbreaking 3
  "minecraft:DURABILITY": 3
  # Thorns 2
  "minecraft:THORNS": 2
```

**Referencing Potions**
To reference just the effect (for string parameters), use the potion's Minecraft name (you can find a list of names in the reference list above)

To reference potions (for potion parameters), use the following keys:

```yml
type: [string - "NIGHT_VISION" for example]
time: (number - seconds | default: 20)
strength: (number | default: 1)
particles: (true/false | default: true)
ambient: (true/false | default: true)
showIcon: (true/false | default: true)
```


# Top level entries

```yml
#in myCustomItem.yml:
name: [string]

item: [item - see below]

block: (block - see below)

info: (optional)
  description: (string)
  usage: (string)
  making: (string)
  obtaining: (string)
  relatedItems: (string list)

canBeUsedGenerically: (true/false | default: false)
canBePlaced: (true/false | default: canBeUsedGenerically if the item is a block, or true if canBeUsedGenerically isn't set and the item is a block)
consumable: (true/false | default: canBeUsedGenerically)
shootable: (true/false | default: canBeUsedGenerically)
glows: (true/false | default: false)

handlers: (handlers - see below)
```

**canBeUsedGenerically**
_boolean — OPTIONAL — default: false_
Whether or not this custom item can be used in place of its native Minecraft counterpart. For example, if the item you create below is cobblestone, and this were set to true, this custom item could be used in crafting recipes in place of cobblestone.
**It is recommended that you keep this false.**

**canBePlaced**
boolean — OPTIONAL — default: same as canBeUsedGenerically if set, otherwise true

If this custom item is a block, whether or not it can be placed. For example, if the item you create below is cobblestone, and this were set to false, players would not be able to build using your custom item.

# [item]

```yml
#in myCustomItem.yml
item:
  material: [string]
  textureID: (number | default: nothing)

  displayName: (string)
  lore: (list of strings)
  enchantments: (list of strings)
  color: (color - see "general info" above)
  headUsername: (string - only valid for player heads)

  durability: (number | default: -1, meaning unbreakable)
  itemDamage: (number | default: 0)
  damageable: (true/false | default: true if durability is set)

  hideDurability: (true/false | default: false)
  hideEnchantments: (true/false | default: false)
  hideFlags: (true/false | default: false)

```

# (block)

See https://github.com/jojodmo/CustomItems/wiki/Creating-a-Custom-Block

# (handlers)

See https://github.com/jojodmo/CustomItems/wiki/Handlers-and-Actions