*This guide assumes you are using EliteMobs ***7.2.23*** or later.*

# First boot

Restart once. 
<details><summary>Why?</summary>EliteMobs sets increases maximum health of your spigot.yml config file the first time the server starts up. This is so Elite mobs can have more than 2000 health. It does not alter the health of any other mob - so it doesn't change vanilla or plugin mobs.

This change requires a restart to actually work.</details>

# Permissions

As of EliteMobs 7.2.23, all recommended permissions are already setup by default. You can see more about permissions [here](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Permissions-and-commands).

# /em setup

You are able to see everything you can and should install in the `/em setup` menu. If you don't have access to it, OP yourself or give yourself the `elitemobs.*` permission. If you don't know how to give permissions, do `/op YourNameHere` from console.

## Adventurer's Guild Hub world

You can download the EliteMobs Guild Hub world [here](https://magmaguy.com/downloads/EliteMobs_adventurers_guild.zip). This is a world that should be put in with the rest of your worlds. This world contains all the NPCs for getting EliteMobs quests, ranks, buying and selling items & more.

## Minidungeons

***Note: you need WorldEdit and WorldGuard for minidungeons to work!*** Additionally, disguises require LibsDisguises!

1) Download the minidungeon from [here](https://discord.gg/Sw3ZSbJ) for free ones or [here](https://discord.gg/wRqWBxK6ZT) for premium ones.

2) Read the `ReadMe.txt` file inside to see how to upload the files

3) From in-game, run the command `/em setup`

Not clear enough? Did something go wrong? [Check this page!](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Dungeon-Packager)

# Recommended plugins

- [WorldGuard](https://dev.bukkit.org/projects/worldguard): Used to setup and protect areas. [EliteMobs flags list](https://github.com/MagmaGuy/EliteMobs/wiki/%5BThird-party-support%5D-Worldguard-flags).
- [WorldGuardExtraFlags](https://www.spigotmc.org/resources/worldguard-extra-flags.4823/): Used for the anti-fly flag, useful to have.
- [PlaceHolderAPI (PAPI)](https://www.spigotmc.org/resources/placeholderapi.6245/): Used to displaying EliteMobs info on other plugins, like for chat. [More info](https://github.com/MagmaGuy/EliteMobs/wiki/%5BPlaceholderAPI%5D-EliteMobs-placeholders).
- [LibsDisguises](https://www.spigotmc.org/resources/libs-disguises-free.81/): Used to disguise Custom Bosses as anything else. [More info](https://github.com/MagmaGuy/EliteMobs/wiki/LibsDisguises-&-Disguising-Custom-Bosses).
- [DiscordSRV](https://www.spigotmc.org/resources/discordsrv.18494/): Used to link EliteMobs announcements to Discord chat. [More info](https://github.com/MagmaGuy/EliteMobs/wiki/DiscordSRV---Discord-broadcasts)