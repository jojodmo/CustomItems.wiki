# Custom Item Textures

## This is only possible for Minecraft versions 1.9 and above. If you're using Minecraft 1.14 or above, you can download some example files [here](https://s3.amazonaws.com/projects.store/spigot/CustomItemsExamplePack.zip)

**IMPORTANT FOR YOUR RESOURCE PACK TO WORK** If you're setting the material for your item (setting `material: "minecraft:APPLE"`, or something like that in your item yml file) **[Make sure to read here](https://github.com/jojodmo/CustomItems/wiki/Adding-Custom-Textures-to-Items#if-you-set-the-material-for-your-item)**, otherwise, your resource pack will not work.

***

**IMPORTANT: READ ABOVE**

Custom Textures enable you to define a custom texture from a resource pack to be used for an item. To add a custom texture:

1. Set the textureID of the item in its item.yml to a number from **1** to **1560**. This will be its texture ID. 
2. Make sure there's a folder under assets/minecraft/models/item. If there is not, create that folder.
3. Download the correct ZIP file for your server's Minecraft version. **If you're using Minecraft 1.14 or above**, download [this file](https://s3.amazonaws.com/projects.store/spigot/CustomItemsModelFiles.zip).

If you're using Minecraft 1.12 or below, download [this file](https://s3.amazonaws.com/projects.store/spigot/CustomItemsModelFiles_MC1.12_OR_BELOW_ONLY.zip).

If you're using Minecraft 1.13, download [this file](https://s3.amazonaws.com/projects.store/spigot/CustomItemsModelFiles_MC1.13_OR_BELOW_ONLY.zip)

**Keep in mind that if you'd like to change the material of an item (change it from a diamond hoe to a sword or something), or use fallback textures (make players without your resource pack see your custom item as a golden ingot, for example), _you'll need to create your own resource pack_ — these are only starter packs. See  [If you set the material for your item](https://github.com/jojodmo/CustomItems/wiki/Adding-Custom-Textures-to-Items#if-you-set-the-material-for-your-item) below**

You should ultimately end up with something akin to this: ![](https://proxy.spigotmc.org/108ebbea5fc5bb7bb3a0d65bc928513db89047b3?url=https%3A%2F%2Fi.imgur.com%2F4Tg3XKJ.png)

4. Go to the `assets/minecraft/textures/item` folder of the resource pack. If this folder doesn't already exist, create it (**it's very important that its exactly `assets/minecraft/textures/item`**)

5. In the `assets/minecraft/textures/item` folder, create a new folder called "custom". This is where you'll be adding all of your custom items.

Now, every time you want to give an item a custom texture, set the texture ID in its .yml file to a unique ID, and then in the `assets/minecraft/textures/item/custom` folder, create a new png file called "texture<id>.png", corresponding to the ID.

For example, if you created a custom item and set its texture ID to 42, its custom texture would be at `assets/minecraft/textures/item/custom/texture42.png`.

After doing this, your file structure should look similar to this:
![](https://proxy.spigotmc.org/778e23c7f250d94bacfef0d834fd10d6a86630c5?url=https%3A%2F%2Fi.imgur.com%2F4q2A7wk.png)

This texture would show up for a custom item with an item file like this:

```YAML
name: "My Custom Textured Item"

item:
 # This corresponds to texture42.png in the resource pack
  textureID: 42
  displayName: "My Custom Item"
```

# Fallback Textures

**Important** if you do this, you'll need to modify your resource pack to work with the fallback texture. Otherwise, you won't see any texture on the item. For more info about doing this, check out [If you set the material for your item](https://github.com/jojodmo/CustomItems/wiki/Adding-Custom-Textures-to-Items#if-you-set-the-material-for-your-item) below

To set the fallback texture for a custom item, all you have to do is set the item's material to whatever you want the fallback texture to be:

```yml
item:
  textureID: 42
  material: "minecraft:STONE_AXE"
```

If a player on your server had your resource pack, they would see this as a custom-textured item. If they didn't have the resource pack, they would see this as a normal Minecraft stone axe.

**IMPORTANT** In Minecraft 1.14 and above, you can set the fallback texture of a custom item to any Minecraft item. However, in Minecraft 1.13 and below, fallback textures are only supported on damageable items, like tools, weapons, and armor.

For more info about how to set up your resource pack for fallback textures, read [If you set the material for your item](https://github.com/jojodmo/CustomItems/wiki/Adding-Custom-Textures-to-Items#if-you-set-the-material-for-your-item) below

# If you set the material for your item

If you set the material for your item, but also give it a custom texture ID, you'll need to modify your resource pack. 

## IMPORTANT — [Read the Minecraft Wiki on creating resource packs](https://minecraft.gamepedia.com/Tutorials/Creating_a_resource_pack) and [The Minecraft Wiki on models](https://minecraft.gamepedia.com/Model) first

### IMPORTANT — This tutorial is just if you don't have any experience with resource packs at all. It is just to help you get custom textures working — it is very basic, and there's a ton of awesome things you can do with resource packs (remember that resource packs are a Minecraft thing — not a CustomItems thing, so you can find tons of great tutorials online). 

Try Googling "Creating a resource pack with custom_model_data", or looking for some video tutorials on YouTube for creating resource packs

## [MC 1.14 and above ONLY]
In Minecraft 1.14 and above, you can use **any material**. Keep in mind that, by default, if you change the material of the item, your custom item will act like that item. If you don't want that, you can add some handlers to change the item's behavior.

For those knowledgeable about resource packs, the item's custom_model_data will be whatever you set the textureID to. If you aren't super knowledgeable about custom_model_data, keep reading!

In this tutorial, we're going to be using a Custom Item with its base material set to "minecraft:DIAMOND_SWORD" and its textureID set to 27:

```yml
# in myCustomItem.yml
item:
  material: "minecraft:DIAMOND_SWORD"
  textureID: 27
```

0. Before you start, make sure you've downloaded the correct starter resource pack using the link above (https://s3.amazonaws.com/projects.store/spigot/CustomItemsExamplePack.zip)

1. First, open up your resource pack folder. Everything we do will be in there. 

2. Find the **/assets/minecraft/models/item** folder in your resource pack.

3. Next, copy the "diamond_hoe.json" file in this folder, and paste it into the same folder with a new name. This new name will be whatever the item material is block is, all lowercase with underscores for spaces. 
  - So, for example, if the base material (what you have "material" set to under "item" in your item.yml) is an oak sapling, re-name it to "oak_sapling.json". In our example, because we're using "minecraft:DIAMOND_SWORD" as our base material, rename it to "diamond_sword.json"

5. Next, if you want, you can change "parent": "item/handheld" to be something else like "parent": "item/block", depending on what you want. Read [The Minecraft wiki on models](https://minecraft.gamepedia.com/Model) for  more info.

6. Now, take a look at this json. **DON'T CHANGE ANYTHING YET**:

```json
{ "predicate": { "custom_model_data": 27 }, "model": "item/custom/dihoe/model27" },
```

This tells you where Minecraft will find the texture file for the given item ID. The one above is for items with "textureID" set to **27** in their item yml file, because "**custom_model_data**" is **27**.

So, for example, you could change this to something like **NOW YOU CAN CHANGE THINGS**:

```json
{ "predicate": { "custom_model_data": 27 }, "model": "item/custom/diswrd/model27" }
```

Now, Minecraft will look at the "/assets/minecraft/models/**item/custom/disword/model27**" file to find the model for the item (instead of the old "/assets/minecraft/models/item/custom/dihoe/model27").

7. You should change all of the "model"s to the correct path for every texture ID you want use. Make sure you ONLY change the "dihoe" part to "**diswrd**" or another folder name like that. **If you change anything before "custom", bad things will happen**.
  - **IMPORTANT**: Minecraft has a limit on the length of the things between the slashes, so make sure you don't make the folder names too long. Otherwise, your resource pack won't work

8. Then, open up the "custom" folder at **/assets/minecraft/models/item/custom**

9. Copy the "dihoe" folder and paste it, and re-name it to your new name that you created above (so, using the example above, we would re-name it to "**diswrd**").

10. Next, find the .json file corresponding to the texture ID you're using. For us, this would be the texture ID **27**, so we would look for "model**27**.json". Open it up.

11. OPTIONAL: If you want, you can make "parent": "item/handheld" if the item is just a normal hand-held item, and "parent": "item/block" if the item is a block (THIS WON'T CHANGE BLOCK TEXTURES — ONLY WHAT THE ITEM LOOKS LIKE IN YOUR HAND).

12. Then, under "textures", the entry under "layer0" will be the location of the png file. For example, if it was "item/**custom/texture27**", this would be the file

/assets/minecraft/textures/item/**custom/texture27.png**

You could change this to some other path. For example, changing it to "item/**custom/diswrd/texture27**" would make the png file be at:

/assets/minecraft/textures/item/**custom/diswrd/texture27.png**

13. Then, just go into that folder and edit the png file to be the texture you want! For example, if we kept "layer0" set to "item/**custom/texture27**", then we would edit the PNG file /assets/minecraft/textures/item/**custom/texture27.png**

14. Then, in your item yml file, just set the "textureID" of the item to be what you edited in the resource pack. So, for us, we would be using "textureID: 27"

```yml
# in myCustomItem.yml
item:
  material: "minecraft:DIAMOND_SWORD"
  textureID: 27
```

15. Now, if you want to use a different textureID (say, 42", just repeat the above steps, replacing everywhere you see a "27" with "42", or whatever textureID you want! (textureID has to be a whole number above 0)

## [MC 1.13 and below]
In Minecraft 1.13 and below, you must use some type of damageable item (like a diamond hoe, diamond sword, bow, etc.). Keep in mind that, by default, if you change the material of the item, your custom item will act like that item. If you don't want that, you can add some handlers to change the item's behavior.

For those knowledgeable about resource packs, the tool's damage will be whatever you set the textureID to. If you aren't super knowledgeable about resource packs, keep reading!

```yml
item:
  material: "minecraft:DIAMOND_SWORD"
  textureID: 2
```

For the item above, in Minecraft 1.14 or above, the item's custom_model_data will be two

In Minecraft 1.13 or below, the tool's damage will be *1560/1562*

It's a little to complicated to include a tutorial on creating a custom resource pack here, but you can find a lot of good YouTube videos online. If you're using Minecraft 1.13 or below, you may find this site helpful, if you already know how to create a resource pack: https://geenium.github.io/damage-value-generator/