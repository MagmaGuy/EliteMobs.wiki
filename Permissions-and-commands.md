**This wiki page is ordered by `Command` - `Permission`**

# Recommended user permissions
`elitemobs.user` - Encapsulates the following permissions:
* `elitemobs.stats`
* `elitemobs.events.kraken`
* `elitemobs.events.balrog`
* `elitemobs.events.fae`
* `elitemobs.checktier`
* `elitemobs.adventurersguild`
* `elitemobs.currency.user`

all of which I recommend. Add this to all players to complete the quick setup.

# User commands (recommended)

Please note that recommended user nodes are already listed above.

`/elitemobs stats` - `elitemobs.stats`

`/elitemobs checktier` - `elitemobs.checktier`

`/ag` `/adventurersguild` - `elitemobs.adventurersguild`

## User permissions (recommended)

Please note that recommended user nodes are already listed above.

`elitemobs.events.kraken` - Allows players to naturally trigger the kraken event

`elitemobs.events.balrog` - Allows players to naturally trigger the balrog event

`elitemobs.events.fae` - Allows players to naturally trigger the fae event

## Built-in economy system

`elitemobs.currency.user` - groups up all permissions needed for users of the plugin as far as the built-in economy goes (`elitemobs.shop`, `elitemobs.customshop`, `elitemobs.pay`, `elitemobs.wallet`, `elitemobs.cointop`)

`/elitemobs shop` - `elitemobs.shop`

`/elitemobs customshop || /elitemobs cshop` - `elitemobs.customshop`

`/elitemobs pay [username] [amount]` - `elitemobs.currency.pay`

`/elitemobs wallet` - `elitemobs.currency.wallet`

`/elitemobs cointop` - `elitemobs.currency.cointop`

***

# Admin commands (recommended)

`elitemobs.*` - Gives access to all aspects of the plugin

`/elitemobs setmaxtier [tierLevel]` - `elitemobs.setmaxtier` - extremely important permission, recommend setting it to 100. More info will be posted elsewhere in the wiki soon.

`/elitemobs gettier [tierLevel]` - `elitemobs.gettier` - Allows admins to obtain an item of a specific tier for testing purposes

`/elitemobs checkmaxtier` - `elitemobs.checkmaxtier`

`/elitemobs getloot` - `elitemobs.getloot`

`/elitemobs giveloot [playerName] [lootName]` - `elitemobs.giveloot`

`/elitemobs spawnmob [entityType] [entityLevel] [entityPower1] [entityPower2] ...` - `elitemobs.spawnmob`

`/elitemobs spawnbossmob [bossMob]` - `elitemobs.spawnbossmob`

`/elitemobs killall aggressiveelites` - `elitemobs.killall.aggressiveelites`

`/elitemobs killall [entitytype] [radius]`- `elitemobs.killall.specificentity`

`/elitemobs killall passiveelites` - `elitemobs.killall.passiveelites`

`/elitemobs simloot [moblevel]` - `elitemobs.simloot`

`/elitemobs reload` - `elitemobs.reload`

`/elitemobs event [eventName]` - `elitemobs.events`

`/elitemobs version` - `elitemobs.version`

***

## Admin permissions

`elitemobs.versionnotification` - True for OPs by default, add it as `-elitemobs.versionnotification` to remove notifications

***

## Built-in economy system

`/elitemobs add [username] [amount]` - `elitemobs.currency.add`

`/elitemobs subtract [username] [amount]` - `elitemobs.currency.subtract`

`/elitemobs set [username] [amount]` - `elitemobs.currency.set`

`/elitemobs check [username]` - `elitemobs.currency.check`

***

# Console-only commands

`/elitemobs spawnmob [worldName] [xCoord] [yCoord] [zCoord] [entityType] [entityLevel] [entityPower1] [entityPower2] ...`

# Non-recommended permissions

`elitemobs.scoreboard` (no commands, just add or remove to display info scoreboards)