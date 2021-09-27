<p align="center">Setup video:</p>

<div align="center"><a href="https://youtu.be/boRg2X4qhw4"><img src="https://i.ytimg.com/vi/boRg2X4qhw4/hqdefault.jpg?sqp=-oaymwEcCPYBEIoBSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLBKCzqqxUu0AB95hcrBAg0VwzJ5XA" alt="video thumbnail"></a></div>


***


*This guide assumes you are using EliteMobs ***7.2.37*** or later.*

# First boot

Restart once. 
<details><summary>Why?</summary>EliteMobs sets increases maximum health of your spigot.yml config file the first time the server starts up. This is so Elite mobs can have more than 2000 health. It does not alter the health of any other mob - so it doesn't change vanilla or plugin mobs.

This change requires a restart to actually work.</details>

# Permissions

As of EliteMobs 7.2.23, all recommended permissions are already setup by default. You can see more about permissions [here](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Permissions-and-commands).

## Adventurer's Guild Hub world & Lairs / Minidungeons

As of EliteMobs 7.2.35, there is now an `imports` folder in the EliteMobs directory. The installation process for the Adventurer's Guild World, Lairs and Minidungeons is the same:

1) Download the files. You can click on the red glass in `/em setup` to get links to the downloads.

2) Upload / move the files to your server's `/plugins/EliteMobs/imports` folder. Make sure you put the **ZIPPED** files inside of the `imports` folder without modifying them in any way, EliteMobs will automatically extract the files and move them to the correct locations.

3) Restart or do `/em reload`. After a few seconds, when you do `/em setup` the indicators for the features you downloaded should be yellow.

**IMPORTANT: [WORLDGUARD](https://dev.bukkit.org/projects/worldguard) AND [WORLDEDIT](https://dev.bukkit.org/projects/worldedit) ARE MANDATORY IF YOU WANT TO INSTALL SOME OF THE CONTENT IN ELITEMOBS!**

4) Click on the yellow glass in the `/em setup` menu to install features! For schematic-based minidungeons, a green message will appear in chat which you can click to install the minidungeon where you are standing.

That's it! **You can find teleports to the installed dungeons & adventurers guild in /em, in the Teleports page!**

[More info on the Adventurer's Guild here!](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Adventurer's-Guild-World)

# Recommended plugins

- [WorldEdit](https://dev.bukkit.org/projects/worldedit): Used to install schematic-based minidungeons.
- [WorldGuard](https://dev.bukkit.org/projects/worldguard): Used to setup and protect areas. [EliteMobs flags list](https://github.com/MagmaGuy/EliteMobs/wiki/%5BThird-party-support%5D-Worldguard-flags).
- [WorldGuardExtraFlags](https://www.spigotmc.org/resources/worldguard-extra-flags.4823/): Used for the anti-fly flag, useful to have.
- [PlaceHolderAPI (PAPI)](https://www.spigotmc.org/resources/placeholderapi.6245/): Used to displaying EliteMobs info on other plugins, like for chat. [More info](https://github.com/MagmaGuy/EliteMobs/wiki/%5BPlaceholderAPI%5D-EliteMobs-placeholders).
- [LibsDisguises](https://www.spigotmc.org/resources/libs-disguises-free.81/): Used to disguise Custom Bosses as anything else. [More info](https://github.com/MagmaGuy/EliteMobs/wiki/LibsDisguises-&-Disguising-Custom-Bosses).
- [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/): Used to link EliteMobs announcements to Discord chat. [More info](https://github.com/MagmaGuy/EliteMobs/wiki/DiscordSRV---Discord-broadcasts)