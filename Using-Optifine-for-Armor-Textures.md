
### Please note on 1.15+ Currently Armor textures don't work.

Start by heading into you texturepack/assets/minecraft
Create a folder called optifine inside that folder create a folder called cit inside that folder create a folder called custom eytras inside that folder create a folder called bugtracker
This file (texturepackassets\minecraft\optifine\cit\custom elytras\bugtracker) is where will be doing our first example. For our example, we will be doing a custom elytra named bugtracker_wings
 (Due to add more examples soon)

# Remember you item .properties files and your texture relating to that item needs to be in the same file

For each item you want to change to a custom texture you need to define certain details, use the template below and create a .properties file in the "optifine\cit\custom elytras\bugtracker" folder of your texture pack. 
 
**inside bugtracker_wings.properties**

    type=elytra
    items=elytra
    texture=bugtracker_wings
    nbt.display.Name=ipattern:Bugtracker Wings

**Note: Properties files can be organized into subfolders of any depth, as long as everything is within the top-level optifine/cit folder.**

Each properties file specifies a list of matching item IDs or names, a replacement texture, and an optional set of rules specifying damage, stack size, or NBT tags.

All property names are case-sensitive. All paths are relative to assets/minecraft unless otherwise stated.

Next, we are going to define the icon so create a file called bugtracker_wings_icon.properties

**inside bugtracker_wings_icon.properties**

    type=item
    items=elytra
    texture.elytra=bugtracker_wings_icon
    texture.broken_elytra=bugtracker_wings_broken_icon
    nbt.display.Name=ipattern:Bugtracker Wings

Next we are going to grab the 3 textures we defined in the two files above

![bugtracker_wings](https://i.imgur.com/Nkc70Aq.png) When saving Name (bugtracker_wings.png)

![bugtracker_wings_icon](https://i.imgur.com/QHFJDwT.png) When saving Name (bugtracker_wings_icon.png)

![bugtracker_wings_broken_icon](https://i.imgur.com/ChXB8hb.png) When saving Name (bugtracker_wings_broken_icon.png)

Now load your pack grab an eytra and rename it Bugtracker Wings and your good to go

### In order to assign this texture to your custom item its easy just name your custom item Bugtracker Wings

There is this example and a shield example (called wooden shield) in the texture pack below
1.15: [Download 1.15 pack](https://drive.google.com/file/d/1vtocM1eELvcjgfkCnnDxsRuLyPebMg20/view?usp=sharing)
1.14: [Download 1.14 pack](https://drive.google.com/file/d/1PoshzjZjc10-MuP4HJY4G2KcQL81Rmz8/view?usp=sharing)

Note the packs are basically exactly the same - just have different version numbers assigned to make them not have the wrong version message 

# This subject on the wiki is still work on progress

