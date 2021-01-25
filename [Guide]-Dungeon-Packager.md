# Index

- [What is the Dungeon Packager?](#what-is-the-dungeon-packager)
- [Required plugins](#required-plugins)
- [How do you use the Dungeon Packager?](#how-do-you-use-the-dungeon-packager)
  * [Setup before using the Dungeon Packager](#setup-before-using-the-dungeon-packager)
  * [Using the Dungeon Packager](#using-the-dungeon-packager)
- [How do you create a Dungeon Package?](#how-do-you-create-a-dungeon-package)
  * [Why would you want to create a Dungeon Package?](#why-would-you-want-to-create-a-dungeon-package)
  * [Creating a Dungeon Package, step-by-step](#creating-a-dungeon-package--step-by-step)
    + [World-based Minidungeons](#world-based-minidungeons)
    + [Distributing world-based Minidungeons](#distributing-world-based-minidungeons)
    + [Schematic-based Minidungeons](#schematic-based-minidungeons)
    + [Distributing schematic-based Minidungeons](#distributing-schematic-based-minidungeons)
- [Sharing Dungeon Packages you've created with the community](#sharing-dungeon-packages-you-ve-created-with-the-community)

# What is the Dungeon Packager?

The Dungeon Packager is a system which allows admins to follow a 1-step installation process to install and uninstall Lairs and Minidungeons.

# Required plugins

In order to use the Dungeon Packager, you will need the following plugins:

1) WorldGuard - protects the Minidungeon
2) (For schematics) WorldEdit ***or*** FastAsyncWorldEdit (FAWE) - Copies the build from a file

# How do you use the Dungeon Packager?

## Setup before using the Dungeon Packager

*Before you use the Dungeon Packager, you need to download the files that it will be using.*

1) Do `/em setup`
2) Browse the packages, and click on what you want to get a link for its download.
3) Download the folders.

*There are two types of files that you might've downloaded, World-based Minidungeons or Schematic-based Minidungeons.*

- World-based Minidungeons are Minidungeons which exist in a completely different world and require the use of the Teleports page in the `/em` menu in order to reach, unless you configure a different plugin to do this differently, like using warps.
- Schematic-based Minidungeon are Minidungeons which can be placed anywhere in your existing worlds. They can also be accessed through the Teleports page in the `/em` menu. They require WorldEdit or FAWE in order to be placed.

4) Upload the folders to your server. Each download has its own ReadMe.txt file. If you are confused about where files go, follow that guide. It's usually 2 lines long. World-based Minidungeons and Schematic-based Minidungeons have slightly different upload procedures.
5) Either restart the server or do `/em reload`

## Using the Dungeon Packager

Assuming everything in the setup was done correctly, you should now be able to see that the `/em setup` has a yellow Minidungeon, ready to install.

1) Click on the yellow Dungeon Package

If it is a world-based Minidungeon, you are done. Players will be able this location by doing `/em` and going to the Teleports page.

If is a schematic-based Minidungeon, then there will be an additional step.

- If this is the first time you're installing the Minidungeon: just pick the location you want the Minidungeon to be pasted in and click on the green line of text.
- If for some reason you already have the building pasted in and just want to place the bosses in the already pasted Minidungeon: click on the red line of text which only installs the Bosses without pasting the build.

Once done, players will be able this location by doing `/em` and going to the Teleports page.

## Common issues with the Dungeon Packages

### The world is clearly wrong - just a normal world

You inserted the wrong folder into the server. ***This is the most common issue.*** The folder that you put into the server should have a bunch of files and folders (like `region`, `world.id`...). A lot of people end up inserting the folder above that into the server which generates a new world.

Here's roughly what a world folder ***should*** look like:

- world
  + DIM-1
  + poi
  + region
  + level.dat
  + level.dat-old
  + session.lock
  + uid.dat
  + world.id

If you have 

- world
  + world
    + DIM-1
    + poi
    + region
    + level.dat
    + level.dat-old
    + session.lock
    + uid.dat
    + world.id

Then you need to put the SECOND world folder into your server.

# How do you create a Dungeon Package?

## Why would you want to create a Dungeon Package?

- ***Safe backups of Minidungeons!*** If you make a Dungeon Package, you'll be able to deploy and redeploy it in any server you want at any time and for any reason.
- ***Easy to turn off and on!*** You can always do `/em setup` and temporarily or permanently turn Dungeon Packages off and on.
- ***Easy to share!*** If you wish to share your creations, Dungeon Packages can just be zipped up and sent to other people. There is a Discord room dedicated to community creations if you are interested!
- ***Teleports!*** Dungeon packages automatically create teleport locations which can be accessed in the Teleports page of the `/em` menu, which might be very useful in a lot of setups.

## Creating a Dungeon Package, step-by-step

Schematics-based and World-based Minidungeons are defined earlier in this page. If you don't understand what this refers to, read that definition.

***This guide assumes you already know how what [World Bosses](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Creating-World-Bosses) are and how to create them, as well as [Custom Bosses](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Creating-Custom-Bosses) and [Custom Loot](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Creating-custom-loot). It also assumes you've already created a few of these to populate your Dungeon Package with. Finally, it assumes that you already have the build or world you'll be using.***

### World-based Minidungeons

World-based Minidungeons are the easiest ones to create.

1) Create a world. You will need a world management plugin for this step - I currently use [Multiverse-Core](https://www.spigotmc.org/resources/multiverse-core.390/).
2) Go around placing your world bosses using the `/em customboss [filename.yml] addSpawnLocation`
3) Create a new yml file in the `dungeonpackages` folder with the name of your dungeon package.
4) Time to add the configuration options:

```yml
playerInfo: |-
  Difficulty: &aEasy
  $bossCount bosses, from level $lowestTier to $highestTier
  &cA cool introductory challenge!
dungeonVersion: 1
teleportPointPitch: 150.0
teleportPointYaw: 0.0
teleportPoint: 0,0,0
isEnabled: true
name: '&8The Dark Spire'
dungeonLocationType: WORLD
customInfo:
- '&fThe first ever high level content!'
- '&fMade for those who want a real challenge!'
- '&6Credits: 69OzCanOfBepis'
downloadLink: patreon.com/magmaguy
dungeonSizeCategory: MINIDUNGEON
worldName: elitemobs_hell_tower
environment: NETHER
protect: true
```

Here's a quick breakdown of what the options do:

```yml
playerInfo: |-
  Difficulty: &aEasy
  $bossCount bosses, from level $lowestTier to $highestTier
  &cA cool introductory challenge!
```

Sets the text to be displayed in the `/em setup` menu once the package is installed. The difficulty is not mandatory, simply suggested formatting. It takes the following placeholders:

- `$bossCount` to display how many Regional Bosses exist in that Minidungeon;
- `$lowestTier` & `$highestTier` to display the lowest and highest boss tiers in that Minidungeon;

```yml
dungeonVersion: 1
```
Sets the installed version of the Minidungeon. This can be used to compare two versions of a Minidungeon package file to see if the file is up-to-date with the latest.

```yml
teleportPointPitch: 150.0
teleportPointYaw: 0.0
teleportPoint: 0,0,0
```
Sets the various teleport location options. `teleportPoint` should not be modified, as the anchor point of the world is the world's spawn location. This basically means that if you change the spawn location, you will change the teleport point. Since this is much easier to do, I recommend you run the command `/setworldspawn` where you want players to be teleported to. `teleportPointPitch` and `teleportPointYaw` might be important since the `/setworldspawn` does not save information about the direction players should be looking at when they teleport. Configure these as normal Minecraft pitch and yaw location settings.

```yml
isEnabled: false
```

Sets whether the Minidungeon is enabled. This option should not be touched, as it is modified by the `/em setup` menu. If you do things out of sequence, there is a decent chance that a bad error will happen.

```yml
name: '&8The Dark Spire'
```

Sets the name of the Minidungeon. This will be used for player displays in the Teleports page of the `/em` menu.

```yml
dungeonLocationType: WORLD
```

Sets what kind of Minidungeon this is. Should be `WORLD` if it is a world-based Minidungeon.

```yml
customInfo:
- '&fThe first ever high level content!'
- '&fMade for those who want a real challenge!'
- '&6Credits: 69OzCanOfBepis'
```

Sets the text to be displayed when the world is not installed nor downloaded in the `/em setup` menu. Takes no placeholders since it can't get data on files that are not on the server.

```yml
downloadLink: patreon.com/magmaguy
```

Sets the download link to be posted on chat when clicking on Minidungeon in `/em setup` that is not currently installed.

```yml
dungeonSizeCategory: MINIDUNGEON
```

Sets the dungeon size category. Valid categories are `LAIR` and `MINIDUNGEON`. Currently does nothing, but will be relevant for later plugin features.

```yml
worldName: elitemobs_hell_tower
```

Sets the name of the world you are using. ***It is crucial that this name matches the folder name of your world. If it does not, the world will not be detected and the package will not work.***

```yml
environment: NETHER
```

Sets the environment of your world. ***It is crucial that this environment matches what your world is actually meant to be. There is a high chance that this will destroy your world if you do it incorrectly!*** [Here is the list of valid names for the different environments.](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/World.Environment.html)


```yml
protect: true
```

Sets whether WorldGuard will automatically protect the region using flags. It is highly recommended that this stays set to true.

5) Restart the server or run the command `/em reload`

Assuming you did the configuration correctly, you are done with the package! You should now be able to enable and disable it through `/em setup`.

### Distributing world-based Minidungeons

If you wish to back it up or distribute it, make sure you get all of the custom bosses, custom items and custom treasure chests, as well as the world, make a copy of them and put them in a zipped file. I highly recommend you follow the same format as the official dungeon packages, meaning that the file is zipped with the following structure:

- Zipped folder
  * world_folder
  * plugins
    + EliteMobs
       - custombosses
         * your_bosses_here
       - customitems
         * your_items_here
       - customtreasurechests
         * your_treasure_chests_here
       - dungeonpackages
         * your_dungeon_package_here

This allows most users to drag and drop files directly on to their server and have it working immediately, though some users may have to adjust the world folder location based on where they customized it to be on their server.

***Important: when packaging for distribution, make sure you UNINSTALL THE MINIDUNGEON FIRST! You don't want to distribute installed minidungeons, you want admins to set them up on their servers!***

### Schematic-based Minidungeons

Schematic-based Minidungeons are the hardest types of Minidungeon to create.

1) Create a schematic file with your build in it. You can create schematics using WorldEdit or FAWE, either should work. ***Important:*** when creating a schematic, be very careful about where you are standing when you create it. ***You should be standing at the place players stand in when they teleport to or enter the building! The only exception to this is in cases where pasting the schematic might be too hard to do correctly from the front of the building.*** 
2) Create a new yml file in the `dungeonpackages` folder with the name of your dungeon package.
3) Time to add the initial dungeon package. Your initial setup should look similar to this:

```yml
playerInfo: |-
  Difficulty: &aEasy
  $bossCount bosses, from tier $lowestTier to $highestTier
  &2The best minidungeon for beginners!
dungeonVersion: 2
isEnabled: false
name: '&fThe Catacombs'
dungeonLocationType: SCHEMATIC
customInfo:
- '&fThe best starter dungeon for players!'
- '&6Credits: Realm of Lotheridon'
downloadLink: patreon.com/magmaguy
dungeonSizeCategory: LAIR
schematicName: elitemobs_catacombs.schem
protect: true
```

```yml
playerInfo: |-
  Difficulty: &aEasy
  $bossCount bosses, from tier $lowestTier to $highestTier
  &2The best minidungeon for beginners!
```

Sets the text to be displayed in the `/em setup` menu once the package is installed. The difficulty is not mandatory, simply suggested formatting. It takes the following placeholders:

- `$bossCount` to display how many Regional Bosses exist in that Minidungeon;
- `$lowestTier` & `$highestTier` to display the lowest and highest boss tiers in that Minidungeon;


```yml
dungeonVersion: 2
```
Sets the installed version of the Minidungeon. This can be used to compare two versions of a Minidungeon package file to see if the file is up-to-date with the latest.

```yml
isEnabled: false
```

Sets whether the Minidungeon is enabled. This option should not be touched, as it is modified by the `/em setup` menu. If you do things out of sequence, there is a decent chance that a bad error will happen.

```yml
name: '&fThe Catacombs'
```

Sets the name of the Minidungeon. This will be used for player displays in the Teleports page of the `/em` menu.

```yml
dungeonLocationType: SCHEMATIC
```

Sets what kind of Minidungeon this is. Should be `SCHEMATIC` if it is a schematic-based Minidungeon.

```yml
customInfo:
- '&fThe best starter dungeon for players!'
- '&6Credits: Realm of Lotheridon'
```

Sets the text to be displayed when the world is not installed nor downloaded in the `/em setup` menu. Takes no placeholders since it can't get data on files that are not on the server.

```yml
downloadLink: patreon.com/magmaguy
```

Sets the download link to be posted on chat when clicking on Minidungeon in `/em setup` that is not currently installed.

```yml
dungeonSizeCategory: LAIR
```

Sets the dungeon size category. Valid categories are `LAIR` and `MINIDUNGEON`. Currently does nothing, but will be relevant for later plugin features.

```yml
schematicName: elitemobs_catacombs.schem
```

Sets the name of the schematic file to be used by this Minidungeon. ***Important*** This must exactly match the name of your schematic file or it will never be detected correctly!

```yml
protect: true
```

Sets whether WorldGuard will automatically protect the region using flags. It is highly recommended that this stays set to true.


4) Go in-game and install your minidungeon via the `/em setup` menu. Make sure that you install it at the correct location. If you are configuring over your existing build, line up your anchor position with your existing build and make sure you set it up without pasting the build in (red text option).

5) Once installed, a few new configuration options should be added either automatically or by you:

```yml
anchorPoint: 115_world,205.5,68.5,269.5,0.0,-0.7390747
teleportPointPitch: 0.0
teleportPointYaw: 0.0
teleportPoint: 0,0,0
corner1: -13,-16,0
corner2: -18,17,52
rotation: 0.0
```

```yml
anchorPoint: 115_world,205.5,68.5,269.5,0.0,-0.7390747
```

This location is key to understanding how the location system works. For the purposes of the relative coordinate system, this is point 0,0,0. This means that every ***relative coordinate*** is relative to this point. As an example, if you go up 1 block from this point, you would be in coordinates 0,1,0. ***Keep in mind, the anchor point is also the point from which the schematic file will be pasted!***

The location itself should be filled in automatically once you install it through the `/em setup` menu.

```yml
teleportPoint: 0,0,0
teleportPointPitch: 150.0
teleportPointYaw: 0.0
```
Sets the various teleport location options. All of the locations here are relative to the anchor point.  
- `teleportPoint` is relative to the anchor point. Ideally, your anchor point would be the same as your teleport point, and you won't have to change this value from 0. However, if for any reason you can't do things this way, you will have to run the command `/em relativecoord [minidungeonFileName]` while standing at the point where you want players to teleport to. This will output a set of 3 relative coordinates for you to put in this setting.
- `teleportPointPitch` and `teleportPointYaw` set the direction the player is facing when they teleport. Configure these as normal Minecraft pitch and yaw location settings.

```yml
corner1: -13,-16,0
corner2: -18,17,52
```

These are the relative coordinates of the corners for the schematic file. You will need to find and add them manually. This works in exactly the same way you would define a WorldGuard region - you go to diametrically opposed corners that together cover the entirety of your build. Once in the corners, run the command `/em relativecoord [minidungeonFileName]` and put the coordinates in for each one of the two diametrically opposite corners.

```yml
rotation: 0.0
```

This sets the rotation of your build compared to the original blueprint, used to set the locations of the build and the bosses correctly regardless of direction. You don't need to touch this value, it is set automatically.

6) Once these settings are all configured, restart or do `/em reload`.

7) Now is time to add your World Bosses. Go to each location you want your bosses to be in and run the command `/em customboss [customBossFileName.yml] addRelativeLocation [minidungeonFileName]`. This will add the entries directly to your packager. Do this until you have added all the bosses you wish to add.

***Note: currently schematic-based dungeons can't package treasure chests! Coming soon.***

You are done creating the package! It should look roughly like this:

```yml
playerInfo: |-
  Difficulty: &aEasy
  $bossCount bosses, from tier $lowestTier to $highestTier
  &2The best minidungeon for beginners!
anchorPoint: 115_world,205.5,68.5,269.5,0.0,-0.7390747
teleportPointPitch: 0.0
teleportPointYaw: 0.0
teleportPoint: 0,0,0
dungeonVersion: 2
isEnabled: true
name: '&fThe Catacombs'
dungeonLocationType: SCHEMATIC
customInfo:
- '&fThe best starter dungeon for players!'
- '&6Credits: Realm of Lotheridon'
relativeBossLocations:
- catacombs_tier_5_evoker_guard_2.yml:2.5,0.5,13.5
- catacombs_tier_5_illusioner_guard_1.yml:-2.5,0.5,14.5
- catacombs_tier_15_boss.yml:0.5,-7.5,45.5
- catacombs_tier_10_miniboss.yml:-8.5,-15.5,36.5
relativeTreasureLocations: []
downloadLink: patreon.com/magmaguy
dungeonSizeCategory: LAIR
schematicName: elitemobs_catacombs.schem
protect: true
rotation: 0.0
corner1: -13,-16,0
corner2: -18,17,52
```

Note that only one location (`anchorPoint`) is real, and all other locations are relative to it!

### Distributing schematic-based Minidungeons

Before you distribute the files, ***make sure you uninstall the Minidungeon! Do not distribute an already installed Minidungeon!*** This is extremely important specifically for schematic-based Minidungeons!

Once you are done uninstalling it, gather up all of the Custom Boss and Custom Item config files required to run your Minidungeon and create your distribution folder. I recommend using the default schematic-based Minidungeon distribution folder format:

- Zipped folder
  * world_folder
  * plugins
    + EliteMobs
       - custombosses
         * your_bosses_here
       - customitems
         * your_items_here
       - customtreasurechests
         * your_treasure_chests_here
       - dungeonpackages
         * your_dungeon_package_here
	+ WorldEdit
	  - schematics
	      * your_schematic_file_here
	+ FastAsyncWorldEdit
	  - schematics
	      * your_schematic_file_here

This allows most users to drag and drop files directly on to their server and have it working immediately, though users will probably want to delete either the WorldEdit folder or the FastAsyncWorldEdit folder depending on which plugin they aren't using.

# Sharing Dungeon Packages you've created with the community

Discord contains a [#community_dungeons](https://discord.gg/7Pnd7EjdZq "#community_dungeons") section where people can share their Minidungeon creations. Feel free to contribute!