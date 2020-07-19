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

# Admin commands (recommended)

\> \> \> `elitemobs.*` - Gives access to all aspects of the plugin < < <

Format: `/em command`- `permission` - description

`/em autosetup` - `elitemobs.autosetup` - Imports the AG guild if it is in the correct directory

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


***

## Admin permissions

`elitemobs.versionnotification` - True for OPs by default, add it as `-elitemobs.versionnotification` to remove notifications


# Console-only commands

`/elitemobs spawn[worldName] [xCoord] [yCoord] [zCoord] [entityType/custombossfilename.yml] [entityLevel] [entityPower1] [entityPower2] ...`
