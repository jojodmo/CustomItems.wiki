# OptiFine's Custom Textures feature used for Armor and Elytra and Shield custom textures.
### Please note on 1.15 +  Currently Armor textures dont work.

## **This is a very new subject and is still WIP on wiki**

Start by heading in to you texturepack\assets\minecraft
Create a folder called optifine inside that folder create a folder called cit
This file (texturepack\assets\minecraft\optifine\cit) is where will be doing all the work
For our example we will be doing a custom elytra named bugtracker_wings (Due to add more examples soon)

For each item you want to change to custom texture, use this template
and create a .properties file in the optifine/cit folder of your texture
pack. 
### So inside bugtracker_wings.properties

    type=elytra
    items=elytra
    texture=bugtracker_wings
    nbt.display.Name=ipattern:Bugtracker Wings

### Note: Properties files can be organized into subfolders of any depth, as long as everything is within the top-level optifine/cit folder.

Each properties file specifies a list of matching item IDs or names, a replacement texture, and an optional set of rules specifying damage, stack size, or NBT tags.

All property names are case-sensitive. All paths are relative to assets/minecraft unless otherwise stated.
