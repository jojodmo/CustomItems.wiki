You can set the custom texture of a block by setting "texture" under the "block" key of the item yml file:

```YAML
name: "Compressed Cobblestone"
item:
  displayName: "&bCUI Golden Block"

canBeUsedGenerically: false
canBePlaced: true

block:
  texture:
    textureID: 42
    color: "00aaff"
```

To get started creating your own block textures, you may want to use an online tool, like this one: https://codecrafted.net/blockdesigner. If you have another tool you like to use, great! Go ahead and use that! If you know how to create resource packs, even better! Just read the section below **For Advanced Users Only**

The website already has everything set up that needs to be set up! Just note that the resource pack generated only works on MC 1.12 — you'll have to modify it to work on MC 1.13+ or older versions (you need to edit the leather_boots.json file), and you'll need to use the correct "textureID" for the texture you'd like. You'll also likely need to take advantage of "layers" which are explained below.

Here's some example files that includes a resource pack and a few Custom Item examples (purpleGemOre.yml is a custom-textured block). This file works for 1.14 and above only:

https://s3.amazonaws.com/projects.store/spigot/CustomItemsExampleFiles.zip


## For Advanced Users Only

If you're an advanced user and have a lot of knowledge on making resource packs, then this section is for you!

Under the texture key, you can have all of the following:

**oldTextureFormat** — optional boolean (default false) — whether or not the old texture format should be used: This has no effect in versions under MC 1.14, but if used on Minecraft 1.14, this will make textureID act on the item's damage rather than it's NBT tag CustomModelData

**textureID** — required number — the texture id of the item. In 1.14+, this is the item's CustomModelData tag. In versions below 1.14 (or if oldTextureFormat is set to true), this is the damage of the item

**material** — optional string (default "LEATHER_BOOTS") — the native Minecraft item that this texture should be applied to. You should only change this if you know what you're doing. Note that the material must be some type of leather armor in order for the "color" key below to work.

**color** — optional color (if not set, the result will be a brownish color) — the color applied to the texture, in hex format (see referencing colors in the item yml quick reference)

In addition to all this, you can also specify up to three layers for the block texture, so that you can significantly reduce the size of your resource pack and use the same textures for different blocks (and change the colors of the textures using the "color" key):

```YAML
block:
  texture:
    layer0:
      textureID: 13
      material: "minecraft:LEATHER_BOOTS"
      oldTextureFormat: false
      color: "444444"
    layer1:
      textureID: 31
      color: "00AAFF"
    layer2:
      textureID: 37
      color: "33AAFF"
```