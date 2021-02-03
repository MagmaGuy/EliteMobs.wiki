# User commands (recommended)

*Note: All player permissions are set to be true by default. This means that they are already set up. If you do not want players to have access to a specific feature via permissions, you will have to deny that player the permission!*

`/elitemobs` / `/em`- Main command, condenses all player info in the plugin in an easy to access menu. *Note:* all other user commands are in this main command.

`/adventurersguild` / `/ag`- In a recommended setup, teleports the player to the adventurer's guild world where they interact with the various EliteMobs NPCS.

`/shareitem`- links an item in chat so other players may see its stats.

`/em help` - lists all commands

The remaining user commands are usually replaced by the use of NPCs or the `/em` interface!

`/em shop` - accesses the shop or teleports players to the Adventurer's Guild Hub

`/em customshop` - accesses the custom shop or teleports players to the Adventurer's Guild hub

`/em wallet` - displays player money

`/em quest` - displays the quest interface or teleports players to the Adventurer's Guild hub

`/em pay <username> <amount>` - lets players pay each other. Transactions are taxed a configurable amount.

`/em rank` - opens the rank menu or teleports players to the Adventurer's Guild hub

`/em trackcustomboss <uuid>` - tracks a custom boss. Note: this is meant to be run from the `/em` menu, as it is impossible for players to guess boss UUIDs

`/em updateitem` - updates the lore of an item in case it desynced. Running it shouldn't ever be necessary under normal conditions

`/em dungeontp <dungeonid>` - teleports a player to a dungeon. Note: this is meant to be run from the `/em` menu, as it is impossible for players to guess dungeon IDs

`/em spawntp` - teleports a playter to a server spawn

***

# Admin commands

\> \> \> `elitemobs.*` - Gives access to all aspects of the plugin < < <

`/em setup`- Opens the main setup menu

`/em setup done` - Stops showing messages on admin login.

`/em setup minidungeon <minidungeonName> - Installs a Minidungeon

`/em setup minidungeon <minidungeonName> noPaste` - Installs a Minidungeon without pasting the WorldEdit schematic

`/em setup minidungeon <minidungeonName>` - Uninstalls a Minidungeon

`/em setup unminidungeon <minidungeonName> noPaste` - Uninstalls a Minidungeon without undoing a WorldEdit paste.

`/em setup area <areaName>` - Protects an area using WorldGuard, used for Minidungeons and the Adventurer's World Hub

`/em spawnelite <entityType> <level> <power1> <power2> <power3>` - Spawns an Elite based on the entity type.

`/em spawnlocationelite <entityType> <worldName> <x> <y> <z> <level> <power1> <power2> <power3>` - Spawns an Elite based on the entity type and location.

`/em spawncustom <fileName>`- Spawns an Elite based on the entity type.

`/em spawnlocationcustom <filename> <worldName> <x> <y> <z>` - Spawns an Elite based on the entity type and location.

`/em spawnsuper <EntityType>`- Spawns a Super Mob based on the entity type.

`/em addSpawnLocation <fileName>` - Adds a spawn location to a Regional Boss.

`/em addRelativeSpawnLocation <customBossFileName> <minidungeonFileName>` - Adds a spawn location to a Regional Boss.

`/em setLeashRadius <fileName> <radius>` - Adds a spawn location to a Regional Boss.

`/em remove` - Permanently removes an Elite Mob entity. Elite/Regional/Super/NPCs all work.

`/em debug <name>` - Opens a debug screen for players or regional bosses.

`/em event <eventName>` - Custom Boss configuration file name

`/em spawnnpc <npcFileName>` - Spawns an NPC

`/em stats` - Gets the stats for the currently active EliteMobs entities and players.

`/em getloot` - Opens a menu where you can get any Custom Loot

`/em getloot <filename>` - Gets a specific custom item

`/em giveloot <filename> <player>` - Gives a specific custom item to a player.

`/em simloot <level>` - Simulates drops from an Elite Mob from the set tier

`/em simloot <level> <times>` - Simulates drops from an Elite Mob from the set tier a set amount of times

`/em version` - Gets the version of the plugin

`/em reload` - Reloads the plugin. Works almost every time.

`/em killaggressive` - Kills all aggressive Elite Mobs.

`/em killaggressive <radius>` - Kills all aggressive Elite Mobs in a radius.

`/em killpassive` - Kills all passive Super Mobs

`/em killpassive <radius>` - Kills all passive Super Mobs in a radius

`/em killtype <entityType>` - Kills all elites of a specific type

`/em killtype <entityType> <radius>` - Kills all elites of a specific type in a radius

`/em gettier <tier>` - Gets debug items for testing purposes

`/em money add <username> <amount>` - Adds a set amount of money to a player

`/em money addall <amount>`- Adds a set amount of money to all online players

`/em money remove <username> <amount>` - Removes a set amount of money from a player

`/em money set <username> <amount>` - Sets the total currency amount of a player

`/em setrank <player> <prestigetier> <guildtier>` - Sets the guild rank of a player.

`/em discord` - Gets the link for the support Discord server.

`/em discord <message>` - Posts a debug message on Discord if DiscordSRV is configured correctly.

`/em unbind` - Unbinds a held soulbound item.

`/em relativecoords <minidungeon>` - Gets the relative coordinated to an installed dungeon.

`/em wallet <player>` - Checks the currency of a specific player.

# Raw permissions:
```
permissions:
  elitemobs.*:
    description: Gives access to all elitemobs commands
    children:
      elitemobs.stats: true
      elitemobs.checktier.others: true
      elitemobs.versionnotification: true
      elitemobs.currency.check.others: true
    default: op
  elitemobs.stats:
    description: Allows players to run /elitemobs stats
    default: op
  elitemobs.version:
    description: Allows players to run /elitemobs version
    default: true
  elitemobs.shop.npc:
    description: Allows players to interact with NPCs for dynamic shops
    default: true
  elitemobs.shop.command:
    description: Allows players to open the dynamic shop menu through commands
    default: true
  elitemobs.customshop.npc:
    description: Allows players to interact with NPCs for dynamic shops
    default: true
  elitemobs.customshop.command:
    description: Allows players to open the dynamic shop menu through commands
    default: true
  elitemobs.currency.pay:
    description: Allows players to run /elitemobs pay [username] [amount]
    default: true
  elitemobs.currency.check:
    description: Allows players to run /elitemobs wallet
    default: true
  elitemobs.currency.check.others:
    description: Allows players to run /elitemobs check [username]
    default: op
  elitemobs.events:
    description: Allows players to launch all events
    default: true
  elitemobs.checktier.others:
    description: Allows players to run /elitemobs checktier [player]
    default: op
  elitemobs.gettier:
    description: Allows players tu run /elitemobs gettier [tier]
    default: op
  elitemobs.versionnotification:
    description: Allows players to get notified about plugin updates
    default: op
  elitemobs.adventurersguild.teleport:
    description: Allows players to teleport to the adventurer's guild hub using /ag
    default: true
  elitemobs.rank.command:
    description: Allows players to open the rank menu through /em rank
    default: true
  elitemobs.rank.npc:
    description: Allows players to access the /em rank menu through NPCs
    default: true
  elitemobs.quest:
    description: Allows players to take on do quests
    default: true
  elitemobs.dungeontp:
    description: Allows players to teleport to an elitemobs-set location
    default: true
  elitemobs.spawntp:
    description: Allows players to teleport to the default spawn location of the server.
    default: true
  elitemobs.back.npc:
    description: Allows players to interact with an npc to go back to a previous location.
    default: true
  elitemobs.shareitem:
    description: Shares a held Elite Item on chat.
    default: true
```