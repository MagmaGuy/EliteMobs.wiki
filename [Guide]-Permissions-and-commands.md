**This wiki page is ordered by `Command` - `Permission`**

# Recommended user permissions

\> \> \> `elitemobs.user` < < <


<details> 
  <summary>Inherited permissions for elitemobs.user</summary>

* `elitemobs.events.kraken`

* `elitemobs.events.balrog`

* `elitemobs.events.fae`

* `elitemobs.checktier`

* `elitemobs.adventurersguild`

* `elitemobs.currency.user`

* `elitemobs.quest`
</details>

I highly recommend just adding `elitemobs.user` to your players.

***

# User commands (recommended)

`/em`- Main command, condenses all player info in the plugin in an easy to access menu. *Note:* all other user commands are in this main command.

`/ag`- In a recommended setup, teleports the player to the adventurer's guild world where they interact with the various EliteMobs NPCS.

`/shareitem`- Links an item in chat so other players may see its stats.

`/em pay [user] [amount]` - Used to allow players to pay each other using EliteMobs currency

Note: The permissions `elitemobs.shop`and `elitemobs.customshop` are broken down into:
`elitemobs.shop.npc`, `elitemobs.shop.command`, `elitemobs.customshop.npc`, `elitemobs.customshop.command` which can be set up if you want to prevent players from using menus or from using npcs. By default, if the adventurer's guild world is installed, players will automatically be prevented from using menus and will be forced to go to the NPCs.

Similarly, the permission `elitemobs.guild.command` can be given to allow players to open their guild menu from anywhere, bypassing the /ag teleportation 
(if configured) by using `/em guild`.

***

# Admin commands

\> \> \> `elitemobs.*` - Gives access to all aspects of the plugin < < <

Format: `/em command`- `permission` - description

`/em setup area [areaName]` - `elitemobs.setup` - Sets up an area to be used for EliteMobs lairs / minidungeons / dungeons / the adventurer's guild

`/elitemobs spawn [entityType/bossFileName] [level]`- `elitemobs.spawnmob` - Spawns a dynamic or custom boss

`/em customboss [filename.yml] addSpawnLocation` - `elitemobs.*` - Sets the spawn location of a regional boss

`/em customboss [filename.yml] setLeashradius [radius]` - `elitemobs.*` - Sets the leash radius of the regional boss

`/em debug [custombossfilename.yml] - `elitemobs.*` - Opens a debug book with info about a custom boss. Also accepts partial file names and partial boss names.

`/em debug [playername]` - `elitemobs.*` - Opens the /em status menu of the target player

`/em event [eventName]`- `elitemobs.*` - Queues an event for the next time an event might happen. Valid events: smalltreasuregoblin, deadmoon, meteor

`/em npc set [npcfilename]` - `elitemobs.npc` - Sets the location on an EliteMobs NPC to be on that location

`/em npc remove [npcfilename]`- `elitemobs.npc`- Removes the NPC from the world

`/em stats` - `elitemobs.stats`- Provides stats for the server

`/elitemobs getloot` - `elitemobs.getloot` - Opens GUI for getting loot

`/elitemobs getloot [filename]` - `elitemobs.getloot` - Gives specific item from configs to command sender

`/elitemobs checkmaxtier` - `elitemobs.checkmaxtier` - Displays info about the maximum settings for items and bosses

`/elitemobs gettier [tierLevel]` - `elitemobs.gettier` - Allows admins to obtain an item of a specific tier for testing purposes

`/elitemobs giveloot [playerName] [filename]` - `elitemobs.giveloot` - Gives the item from the filename to the player

`/elitemobs simloot [level]`- `elitemobs.simloot` - Simulates a random loot drop for that level

`/elitemobs version` - `elitemobs.*`- Displays the installed EliteMobs version

`/elitemobs reload` - `elitemobs.*` - Reloads some aspects of EliteMobs (not all)

`/elitemobs killall aggressiveelites` - `elitemobs.killall.aggressiveelites` - Kills all aggressive elites (not super mobs)

`/elitemobs killall [entitytype] [radius]`- `elitemobs.killall.specificentity`

`/elitemobs killall passiveelites` - `elitemobs.killall.passiveelites`

`/elitemobs gettier [tier]`- `elitemobs.*` - Spawns debug armor and weapons of that tier

`/elitemobs add [player] [amount]` - `elitemobs.currency.add` - Adds that amount of EliteMobs currency to that player

`/elitemobs addall [amount]` - `elitemobs.currency.add` - Adds that amount of EliteMobs currency to all online players

`/elitemobs subtract [player] [amount]` - `elitemobs.currency.subtract` - Removes that amount of EliteMobs currency from that player

`/elitemobs set [player] [amount] - `elitemobs.currency.set` - Sets that player's EliteMobs currency to that amount

`/elitemmobs setrank [player] [prestigeTier] [guildTier]`- `elitemobs.*` - Sets that player's prestige and guild tiers

`/elitemobs discord`- `elitemobs.*` - Displays the discord server link for EliteMobs support & discussion

`/elitemobs discord [message]` - Sends a discord message to the discord room configured to broadcast EliteMobs messages. Should be used for testing the discord link.

`/elitemobs usepermissions`- OP players only - sets EliteMobs to use permissions plugins to manage access to commands and features.

`/elitemobs dontusepermissions`- OP players only - sets EliteMobs to use the recommended settings for players commands and features.

***

## Admin permissions

`elitemobs.versionnotification` - True for OPs by default, add it as `-elitemobs.versionnotification` to remove notifications


# Console-only commands

`/elitemobs spawn [worldName] [xCoord] [yCoord] [zCoord] [entityType/custombossfilename.yml] [entityLevel] [entityPower1] [entityPower2] ...`

# Raw permissions:
```
permissions:
  elitemobs.*:
    description: Gives access to all elitemobs commands
    children:
      elitemobs.stats: true
      elitemobs.getloot: true
      elitemobs.simloot: true
      elitemobs.reload.configs: true
      elitemobs.reload.loot: true
      elitemobs.giveloot: true
      elitemobs.spawnmob: true
      elitemobs.killall.aggressiveelites: true
      elitemobs.killall.passiveelites: true
      elitemobs.killall.specificentity: true
      elitemobs.currency.user: true
      elitemobs.currency.admin: true
      elitemobs.currency.cointop: true
      elitemobs.events.*: true
      elitemobs.checktier: true
      elitemobs.checktier.others: true
      elitemobs.npc: true
      elitemobs.customboss: true
      elitemobs.debug: true
      elitemobs.discord: true
      elitemobs.autosetup: true
      elitemobs.versionnotification: true
      elitemobs.user: true
    default: op
  elitemobs.currency.user:
    description: Gives access to the commands users need to use the economy features (shops, paying other players)
    children:
      elitemobs.shop: true
      elitemobs.customshop: true
      elitemobs.currency.pay: true
      elitemobs.currency.wallet: true
      elitemobs.currency.cointop: true
  elitemobs.currency.admin:
    description: Gives access to the commands admins need to set economy values
    children:
      elitemobs.currency.subtract: true
      elitemobs.currency.set: true
      elitemobs.currency.check: true
      elitemobs.currency.add: true
  elitemobs.killall.*:
    description: Allows players to run all /elitemobs kill variations
    children:
      elitemobs.killall.aggressiveelites: true
      elitemobs.killall.passiveelites: true
      elitemobs.killall.specificentity: true
  elitemobs.user:
    description: Gives access to all recommended user commands
    children:
      elitemobs.stats: true
      elitemobs.events.kraken: true
      elitemobs.events.balrog: true
      elitemobs.events.fae: true
      elitemobs.checktier: true
      elitemobs.adventurersguild: true
      elitemobs.currency.user: true
      elitemobs.guild: true
      elitemobs.quest: true
  elitemobs.stats:
    description: Allows players to run /elitemobs stats
    default: op
  elitemobs.version:
    description: Allows players to run /elitemobs version
    default: true
  elitemobs.getloot:
    description: Allow players to run /elitemobs getloot
    default: op
  elitemobs.simloot:
    description: Allow players to run /elitemobs simloot
    default: op
  elitemobs.reload:
    decription: Allow players to run /elitemobs reload config
    default: op
  elitemobs.giveloot:
    description: Allow players to run /elitemobs giveloot [playername] random/[loot name]
    default: op
  elitemobs.spawnmob:
    description: Allow players to run /elitemobs SpawnMob [mobType] [mobLevel] [mobPower] [mobPower(just keep adding until done)]
    default: op
  elitemobs.killall.aggressiveelites:
    description: Allows players to run /elitemobs kill aggressive
    default: op
  elitemobs.killall.passiveelites:
    description: Allows players to run /elitemobs kill passive
    default: op
  elitemobs.killall.specificentity:
    description: Allows players to run /elitemobs kill [entityType]
    default: op
  elitemobs.shop:
    description: Allows players to run /elitemobs shop and interact with npcs
    children:
      elitemobs.shop.npc: true
      elitemobs.shop.command: true
    default: op
  elitemobs.shop.npc:
    description: Allows players to interact with NPCs for dynamic shops
    default: op
  elitemobs.shop.command:
    description: Allows players to open the dynamic shop menu through commands
    default: op
  elitemobs.customshop:
    decription: Allows players to run /elitemobs customshop
    children:
      elitemobs.customshop.npc: true
      elitemobs.customshop.command: true
    default: op
  elitemobs.customshop.npc:
    description: Allows players to interact with NPCs for dynamic shops
    default: op
  elitemobs.customshop.command:
    description: Allows players to open the dynamic shop menu through commands
    default: op
  elitemobs.currency.pay:
    description: Allows players to run /elitemobs pay [username] [amount]
    default: op
  elitemobs.currency.add:
    description: Allows players to run /elitemobs add [username] [amount]
    default: op
  elitemobs.currency.subtract:
    description: Allows players to run /elitemobs subtract [username] [amount]
    default: op
  elitemobs.currency.set:
    description: Allows players to run /elitemobs set [username] [amount]
    default: op
  elitemobs.currency.check:
    description: Allows players to run /elitemobs check [username]
    default: op
  elitemobs.currency.check.others:
    description: Allows players to run /elitemobs wallet
    default: op
  elitemobs.events:
    description: Allows players to launch all events
    default: op
  elitemobs.checktier:
    description: Allows players to run /elitemobs checktier
    default: op
  elitemobs.checktier.others:
    description: Allows players to run /elitemobs checktier [player]
    default: op
  elitemobs.checkmaxtier:
    description: Allows players to run /elitemobs checkmaxtier
    default: op
  elitemobs.gettier:
    description: Allows players tu run /elitemobs gettier [tier]
    default: op
  elitemobs.versionnotification:
    description: Allows players to get notified about plugin updates
    default: op
  elitemobs.adventurersguild:
    description: Allows players to use the /ag command to set their difficultyTranslation level and get quests
    children:
      elitemobs.adventurersguild.teleport: true
      elitemobs.adventurersguild.menu: true
    default: op
  elitemobs.adventurersguild.teleport:
    description: Allows players to teleport to the adventurer's guild hub using /ag
    default: op
  elitemobs.adventurersguild.menu:
    description: Allows players to open the adventurer's guild menu through /ag
    default: op
  elitemobs.npc:
    description: Allows players to set the location of a specific NPC
    default: op
  elitemobs.autosetup:
    description: Allows players to run /em autosetup. This is used for setting up the adventurer's guild map
    default: op
  elitemobs.guild:
    description:  Allows players to run /em guild. This is used to set the difficulty level.
    default: op
    children:
      elitemobs.guild.menu: true
      elitemobs.guild.npc: true
  elitemobs.guild.menu:
    description: Allows players to access the /em guild menu through a command.
    default: op
  elitemobs.guild.npc:
    description: Allows players to access the /em guild menu through NPCs
    default: op
  elitemobs.quest:
    description: Allows players to take on do quests
    default: op
  elitemobs.customboss:
    description: Allows admins to edit Custom Boss settings
    default: op
  elitemobs.discord:
    description: Allows admins to see the link to the EliteMobs discord channel and to send messages to the linked Discord channel for testing announcements
    defaut: op
  elitemobs.debug:
    description: Allows admins to the the various debug screens in EliteMobs
    default: op
```