*This page still needs to be made. All of this info is available on the SpigotMC website at under "Spoiler: Quick-start guide to adding custom items" [spigotmc.org/resources/CustomItems.63848/](https://www.spigotmc.org/resources/.63848/) — it just needs to be formatted for here*

# Creating a Custom Item
### Note: Any file prefixed with two underscores, like _ _ignore.yml, will be ignored.

Custom Items are distinguished by _custom ids_, these ids must be unique and not already be a Minecraft id.

Examples of **valid** ids:
* compressedCobblestone
* compressedDirt
* magicWand

Examples of **invalid** ids:
* dirt
* stone
* diamond

### File
The first step of creating a custom item is creating its YML file. Simply put its ID suffixed by `.yml`. Within this yml file you will configure your item. Once you've created the file, open it using a text editor, you will need to write a few lines in order make the item valid.

```yml
#in myCustomItem.yml:
name: "My Custom Item"

canBeUsedGenerically: [true/false]
canBePlaced: [true/false]
item: [item]
```

**canBeUsedGenerically**
_boolean — OPTIONAL — default: false_
Whether or not this custom item can be used in place of its native Minecraft counterpart. For example, if the item you create below is cobblestone, and this were set to true, this custom item could be used in crafting recipes in place of cobblestone.
**It is recommended that you keep this false.**

**canBePlaced**
boolean — OPTIONAL — default: same as canBeUsedGenerically if set, otherwise true

If this custom item is a block, whether or not it can be placed. For example, if the item you create below is cobblestone, and this were set to false, players would not be able to build using your custom item.

### Item
The next item to add is... `item`. This will the the item that your custom item appears and functions as.

**material**
_string — REQUIRED_
The Minecraft material of the item. A list of materials is available here:
https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html

**displayName**
_string — REQUIRED_
The display name of the item. You can add color codes to this string with &

**lore**
_string list — OPTIONAL_
A list of strings, each line corresponding to a line of lore on the item. You can add color codes to these strings with & as well, and by default, each line is displayed gray.

**enchantments**
_map — OPTIONAL_
The enchantments that should be added to this item. For each enchantment you want to add, provide the enchantment name as a new key under the enchantments key, and set it to the level of the enchantment. This also works for enchantments from other plugins.

**color**
string or map — OPTIONAL
The color of the item if it is leather armor or a potion. You can either provide the color as a six-digit hexadecimal string like "00A7FF", or you can provide the keys "red", "green", and "blue" under "color", and give a number between 0 and 255 for each.

An example of a custom item configuration
```yml
item:
      material: LEATHER_CHESTPLATE
      displayName: "&6My Custom Item"
      lore:
         - "This is line one"
          - "This is line two"
          - "&lThis&7 line is &cformatted"
     itemDamage: 24
     enchantments:
        #Add the enchantments Thorns 2
         "minecraft:THORNS": 2
     color: "00AAFF"
     # making color from RGB values
     color:
         red: 10
         green: 127
         blue: 255
```