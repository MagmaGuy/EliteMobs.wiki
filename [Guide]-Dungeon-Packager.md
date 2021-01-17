# Index

- [What is the Dungeon Packager?](#what-is-the-dungeon-packager-)
- [Required plugins](#required-plugins)
- [How do you use the Dungeon Packager?](#how-do-you-use-the-dungeon-packager-)
  * [Setup before using the Dungeon Packager](#setup-before-using-the-dungeon-packager)
  * [Using the Dungeon Packager](#using-the-dungeon-packager)
- [How do you create a Dungeon Package?](#how-do-you-create-a-dungeon-package-)
  * [Why would you want to create a Dungeon Package?](#why-would-you-want-to-create-a-dungeon-package-)
  * [Creating a Dungeon Package, step-by-step](#creating-a-dungeon-package--step-by-step)
    + [World-based Minidungeons](#world-based-minidungeons)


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

# How do you create a Dungeon Package?

## Why would you want to create a Dungeon Package?

- ***Safe backups of Minidungeons!*** If you make a Dungeon Package, you'll be able to deploy and redeploy it in any server you want at any time and for any reason.
- ***Easy to turn off and on!*** You can always do `/em setup` and temporarily or permanently turn Dungeon Packages off and on.
- ***Easy to share!*** If you wish to share your creations, Dungeon Packages can just be zipped up and sent to other people. There is a Discord room dedicated to community creations if you are interested!
- ***Teleports!*** Dungeon packages automatically create teleport locations which can be accessed in the Teleports page of the `/em` menu, which might be very useful in a lot of setups.

## Creating a Dungeon Package, step-by-step

Schematics-based and World-based Minidungeons are defined earlier in this page. If you don't understand what this refers to, read that definition.

***This guide assumes you already know how what [World Bosses](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Creating-World-Bosses) are and how to create them, as well as [Custom Bosses](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Creating-Custom-Bosses) and [Custom Loot](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Creating-custom-loot). It also assumes you've already created a few of these to populate your Dungeon Package with.***

### World-based Minidungeons

World-based Minidungeons are the easiest ones to create.

1) Create a world. You will need a world management plugin for this step - I currently use [Multiverse-Core](https://www.spigotmc.org/resources/multiverse-core.390/). For the purposes of this guide, I will use the name `tutorial_minidungeon`.
2) Go around placing your world bosses using the `/em customboss [filename.yml] addSpawnLocation`
3) Create a new yml file in the `dungeonpackages` folder with the name of your dungeon package. For the purposes of this guide, I will use the name `tutorial_minidungeon_package.yml`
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
relativeBossLocations:
- ''
relativeTreasureLocations:
- ''
downloadLink: patreon.com/magmaguy
dungeonSizeCategory: MINIDUNGEON
worldName: elitemobs_hell_tower
environment: NETHER
protect: true
rotation: 0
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
relativeBossLocations:
- ''
relativeTreasureLocations:
- ''
```

These options do not need to be set for the World based Minidungeons as the boss files will carry that info correctly. They are reserved for schematic-based Minidungeons.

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

```yml
rotation: 0
```

This setting is not relevant to World-based Minidungeons.