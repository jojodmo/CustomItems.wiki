# Custom Item Textures

## This is only possible for Minecraft versions 1.9 and above. If you're using Minecraft 1.14 or above, you can download some example files [here](https://s3.amazonaws.com/projects.store/spigot/CustomItemsExamplePack.zip)

**IMPORTANT FOR YOUR RESOURCE PACK TO WORK** If you're setting the material for your item (setting `material: "minecraft:APPLE"`, or something like that in your item yml file) **[Make sure to read here](https://github.com/jojodmo/CustomItems/wiki/Adding-Custom-Textures-to-Items#if-you-set-the-material-for-your-item)**, otherwise, your resource pack will not work.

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

### IMPORTANT
**This tutorial is just if you don't have any experience with resource packs at all**, just to help you get custom textures working — it is very basic, and there's a ton of awesome things you can do with resource packs (remember that resource packs are a Minecraft thing — not a CustomItems thing, so you can find tons of great tutorials online). 

Try Googling "Creating a resource pack with custom_model_data"

## [MC 1.14 and above ONLY]
In Minecraft 1.14 and above, you can use **any material**. Keep in mind that, by default, if you change the material of the item, your custom item will act like that item. If you don't want that, you can add some handlers to change the item's behavior.

For those knowledgeable about resource packs, the item's custom_model_data will be whatever you set the textureID to. If you aren't super knowledgeable about custom_model_data, keep reading!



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