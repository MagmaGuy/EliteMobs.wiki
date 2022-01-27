- [Creating custom bosses](#creating-custom-bosses)
- [Webapp](#webapp)
- [Before you begin](#before-you-begin)
  * [Example boss](#example-boss)
  * [isEnabled](#isenabled)
  * [entityType](#entitytype)
  * [name](#name)
  * [level](#level)
  * [timeout](#timeout)
  * [isPersistent](#ispersistent)
  * [healthMultiplier](#healthmultiplier)
  * [damageMultiplier](#damagemultiplier)
  * [helmet/chestplate/leggings/boots/mainhand/offhand](#helmet-chestplate-leggings-boots-mainhand-offhand)
  * [isBaby](#isbaby)
  * [powers](#powers)
  * [boss phases](#boss-phases)
  * [regional boss](#regional-boss)
  * [spawnMessage](#spawnmessage)
  * [deathMessage](#deathmessage)
  * [deathMessages](#deathmessages)
  * [escapeMessage](#escapemessage)
  * [locationMessage](#locationmessage)
  * [uniqueLootList](#uniquelootlist)
    + [Special values](#special-values)
  * [dropsEliteMobsLoot](#dropselitemobsloot)
  * [dropsVanillaLoot](#dropsvanillaloot)
  * [trails](#trails)
  * [onDamageMessages](#ondamagemessages)
  * [onDamagedMessages](#ondamagedmessages)
  * [mountedEntity](#mountedentity)
  * [announcementPriority](#announcementpriority)
  * [followDistance](#followdistance)
  * [onDeathCommands](#ondeathcommands)
  * [onSpawnCommands](#onspawncommands)
  * [onCombatEnterCommands:](#oncombatentercommands-)
  * [onCombatLeaveCommands:](#oncombatleavecommands-)
  * [disguise](#disguise)
  * [customModel](#custommodel)
  * [frozen](#frozen)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# Creating custom bosses

# Webapp

[ You can quickly create custom bosses in this link!](https://magmaguy.com/EliteMobs_webapp/webapp.html)

# Before you begin

**Please note that the smallest possible configuration file for a Custom Boss is:**
```yml
entityType: TYPE
```

**All other fields are optional.**

## Example boss

Firstly, you need to know where to find the custom bosses. All EliteMobs custom bosses are in the ~/EliteMobs/custombosses folder (where ~ is whatever your plugin directory is).

Each custom boss is stored as its own file, meaning that if you want to create bosses you'll need to create a new file and upload it to this directory. I recommend you following the naming format (meaning names_are_lowercase_and_separated_with_underscores.yml).

By default, EliteMobs comes preloaded with a default Custom Boss in the configuration file `test_boss.yml` which exists to help admins learn the capabilities of these bosses. We'll be using this boss as an example throughout this guide. This file has the following settings:

```yml
isEnabled: true
entityType: ZOMBIE
name: '&eTest boss'
level: dynamic
timeout: 10
isPersistent: false
healthMultiplier: 2.0
damageMultiplier: 0.5
helmet: GOLDEN_HELMET
chestplate: IRON_CHESTPLATE
leggings: LEATHER_LEGGINGS
boots: CHAINMAIL_BOOTS
mainHand: GOLDEN_AXE
offHand: SHIELD
isBaby: false
powers:
- invulnerability_knockback.yml
spawnMessage: A test boss has been spawned!
deathMessage: A test boss has been slain by $players!
escapeMessage: A test boss entity has escaped!
locationMessage: 'Test entity: $location'
uniqueLootList:
- magmaguys_toothpick.yml:1
dropsEliteMobsLoot: true
dropsVanillaLoot: true
trails:
- BARRIER
onDamageMessages:
- I've hit you!
onDamagedMessages:
- I've been hit!
```

## isEnabled

`isEnabled` sets whether or not the Custom Boss is enabled. ***Important:*** if you disable Elite Mobs associated to events, you will cause errors. You need to disable the events in the events folder instead. This is only meant to prevent Custom Bosses to spawn from commands.

## entityType

`entityType` sets the type of entity the Boss Mob will be. ***This uses the Spigot API values which you can find [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html). Only entity types that can be Elite Mobs in the first place can be Custom Bosses (the entities in the mobproperties folder).***

Example:

```yml
entityType: ZOMBIE
```

## name

`name` sets the display name of the Custom Boss. ***If you want to use color codes, make sure you surround your name with '' (such as '&2Test')***

Example:

```yml
name: "$level &cCool boss!"
```

Placeholders:

Names have the following placeholders. To exemplify what this looks like, let's assume the boss is level 1.

- `$level` - "$level Cool boss" - 1 Cool boss
- `$normalLevel` - "$normalLevel Cool boss" - [1] Cool boss
- `$minibossLevel`- "$minibossLevel Cool boss" - 〖1〗 Cool boss
- `$bossLevel` - "$bossLevel Cool boss" - 『1』 Cool boss
- `$reinforcementLevel` - "$reinforcementLevel Cool boss" - 〔1〕 Cool Boss
- `$eventBossLevel`- "$eventBossLevel Cool boss" - 「1」 Cool boss

Note: all placeholders other than `$level` come with their own color codes.

## level

`level` sets the level of the Custom Boss. The valid options for these are:

* ***Any positive natural numeric value***
* ***`dynamic`***

Using a positive natural number (such as a number between `1` and `1500`) will force the Custom Boss to always use that level.

`dynamic` sets the mob level to be challenging for the highest tier player currently online. As such, no one in the server will find it easy to kill, although lower tier players will have a particularly hard time at it. Also note that this is ignored in the spawn command, as you set the level in the command arguments.

Example:

```yml
level: 1
```

## timeout

`timeout` sets the amount of time, ***in minutes***, that passes before the Custom Boss "escapes" or, in other words, automatically despawns. When set to `0`, the Custom Boss will never despawn from a timeout.

Example:

```yml
timeout: 20
```

## isPersistent

`isPersistent` sets whether the Custom Boss can survive a chunk unload. This is recommended for big bosses, but not for minions / trash mobs. Too many active persistent Custom Bosses may cause some performance issues (when in the hundreds).

Example:

```yml
isPersistent: true
```

## healthMultiplier

`healthMultiplier` modifies the amount of hit necessary to kill a Custom Boss. Values between `0.0001` and `0.9999` lower the amount of hits needed to kill the Custom Boss. Values above `1` increase the amount of hits needed to kill the Custom Boss. This multiplier doesn't actually change the health, just give it damage reduction or damage increase (armor), but it is called `healthMultiplier` for the sake of simplicity.

Example: 

```yml
healthMultiplier: 1.5
```

## damageMultiplier

`damageMultiplier` modifies the damage the Custom Boss deals to players. Values between `0.0001` and `0.9999` lowers the damage. Values above `1` increase it. Does not affect the custom damage of some very specific powers (such as the GoldShotgun).

Example:

```yml
damageMultiplier: 1.5
```

## damageModifiers

`damageModifiers` modifies the damage the Custom Boss takes from players. This allows you to set specific weapons that bosses are weak or resistant against.

Example:

```yml
damageModifiers:
- material:DIAMOND_SWORD,multiplier:0.8
- material:TRIDENT,multiplier:2.0
```

In this example, bosses will only take 80% damage from diamond swords (or 20% less), but will take 200% damage from tridents (or 2x more).

## normalizedCombat

`normalizedCombat` modifies the boss' damage and max health to follow the settings in MobCombatSettings.yml for the normalized entity. This is useful for creating dungeons, as you no longer have to consider the base damage of each entity type when balancing for combat.

Example:
```yml
normalizedCombat: INTEGER
```

## helmet/chestplate/leggings/boots/mainhand/offhand

`helmet`/`chestplate`/`leggings`/`boots`/`mainHand`/`offHand` set the items in those slots. ***This uses the Spigot API values which you can find [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).*** This only affects entity types that can wear armor.

**Note:** This field also lets you set custom models for items. To set the custom model ID, add the ID after the material type following this format: `ITEM_MATERIAL:ID`. Example: `DIAMOND_SWORD:1` sets the boss to wear a diamond sword with the custom model #1 in your texture pack.

**Note 2:** This field also lets you set custom leather colors with the format `ITEM_MATERIAL:CODE` where the code is the hexadecimal representation of the color. Example: `LEATHER_LEGGINGS:0x000000` would create black leggings. You can the hex codes with the format `0xCODE` [here](https://www.w3schools.com/colors/colors_hexadecimal.asp).

Example:

```yml
helmet: 198c4123-cafc-45df-ba79-02a421eb8ce7
chestplate: DIAMOND_CHESTPLATE:1
leggings: LEATHER_LEGGINGS:0x000000
boots: NETHERITE_BOOTS
mainHand: DIAMOND_SWORD
offHand: SHIELD
```


## isBaby

`isBaby` sets whether that Custom Boss is spawned as a baby entity. This is only applicable for entity types that can have baby entity variants, such as Zombies.

Example:
```yml
isBaby: true
```

## powers

`powers` lists the powers that the Custom Boss has. These powers are the filenames of the powers that can be found the in `~/EliteMobs/powers` directory. Some entity types can't have certain powers, and though I can not provide a full list of incompatibilities, I'll let you know that the Phantom entity is prone to causing a some issues. These are not fixable, as they are vanilla Minecraft limitations.

Example:

```yml
powers:
- hyper_loot.yml
```

**Note: Do you want the boss to spawn reinforcements?** [Click here!](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Creating-Custom-Reinforcements)

## boss phases

Phase bosses make the boss completely change once certain health thresholds are reached, which can be used to make the boss harder or just completely different as players kill the boss.

[Click here to see how to create a boss with phases!](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Creating-Boss-Phases)

## regional boss

Regional Bosses are bosses that stick to a specific region, respawn on a timer and get dragged back to their spawn point if they leave their region. Regional Bosses are also able to spawn and despawn blocks while entering and leaving combat.

[Click here to see how to create a regional boss!](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Creating-World-Bosses)


## spawnMessage

`spawnMessage` sets the message that gets broadcasted to players upon Custom Boss spawn.

Example:

```yml
spawnMessage: I rise once more!
```

**Note: this relies on the announcementPriority to be displayed!** 


## deathMessage

`deathMessage` sets the message that gets broadcasted to players upon Custom Boss death. This uses the `$players$ placeholder which gets replaced with a list of all the players that participated in killing the Custom Boss using their display name.

Example:

```yml
deathMessage: Physical damage, my only weakness!
```

**Note: this relies on the announcementPriority to be displayed!** 


## deathMessages

`deathMessages` sets a list of messages that get broadcasted to players upon Custom Boss Death. This is far more extensive than the deathMessage option, and follows this format:

```yml
deathMessages:
- '&e&l---------------------------------------------'
- '&4The Test Boss has been killed!'
- '&c&l    1st Damager: $damager1name &cwith $damager1damage damage!'
- '&6&l    2nd Damager: $damager2name &6with $damager2damage damage!'
- '&e&l    3rd Damager: $damager3name &ewith $damager3damage damage!'
- '&4Slayers: $players'
- '&e&l---------------------------------------------'
```

As you can see, it uses the following placeholders: `$damager1name`, `$damager2name`, `$damager3name`, `$damager1damage`, `$damager2damage`, `$damager3damage` and `$players`. `$damager1name` etc. display the display name of the player. `$damager1damage`etc. display the damage the player has dealt to the boss throughout the fight. `$players` displays a list of all damagers. Numbers 1-3 go through players from the highest damage dealt to the lower damage dealt.

**Note: this relies on the announcementPriority to be displayed!** 

## escapeMessage

`escapeMessage` sets the message that gets broadcasted to players upon Custom Boss escape. This only happens if a `timeout` time has been set for the Custom Boss, and when that time has elapsed.

```yml
escapeMessage: "Sayonara!"
```

**Note: this relies on the announcementPriority to be displayed!** 


## locationMessage

`locationMessage` sets the message shown in the BossBar. This is used to track both Custom Boss health and its location in the server. It uses the following placeholders:
- $distance - Gets replaced with the distance the player is from the Custom Boss. This is the preferable option.
- $location - Gets replaced with the x y z location coordinates of the Custom Boss


Example:

```yml
locationMessage: "&4Cool boss: $distance blocks away!"
```

**Note: this relies on the announcementPriority to be displayed!** 


## uniqueLootList

`uniqueLootList` sets the loot that drops from the custom boss. This is a list of items which follows the following format:

* ***`itemFilename.yml:chanceToDrop`***

The `itemFilename.yml` field is filled with the file name of the custom item in the `~/EliteMobs/customitems` directory. In our case, it's `magmaguys_toothpick.yml`. The `chanceToDrop` is a value between `0` and `1` which expresses the odds of the item dropping. `0` expresses a 0% chance to drop, whereas `1` expresses a 100% chance to drop. `0.5` is 50%.

The item dropped does not necessarily have to have the `unique` `itemType` tag.

### Special values

Unique loot accepts the following special values:

- `minecraft:type=ITEM_TYPE:amount=AMOUNT:chance=CHANCE` - Drops vanilla Minecraft items. [Valid types can be seen here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html). Amount sets the amount of items to drop. Chance sets the chance to drop, where `1`is 100% and `0.5` is 50%.
- `SCRAP:level=x-y:amount=x-y:ignorePlayerLevel=x:chance:x` - Drops EliteMobs scrap. `level=x-y` sets the level range to be randomized. `amount=x-y` sets the range of amounts to be randomized. `ignorePlayerLevel=x` sets whether or not the player level will be ignored, defaults to not ignored. If ignored, players will be able to obtain loot they would otherwise be too low level for.
- `UPGRADE_ITEM:level=x-y:amount=x-y:ignorePlayerLevel=x:chance:x` - Drops EliteMobs upgrade items. Same format as for `SCRAP`.
- `itemFilename.yml:chanceToDrop:your.permission` - Sets a permission which the player must have in order to be able to roll for this loot.


Example:

```yml
- magmaguys_toothpick.yml:1
- minecraft:type=DIAMOND:amount=1:chance=0.9
- SCRAP:level=5-10:amount=10-20:ignorePlayerLevel=false:chance=0.5
- UPGRADE_ITEM:level=5-10:amount=1-2:ignorePlayerLevel=false:chance=0.1
- magmaguys_toothpick.yml:0.5:elitemobs.*
```


## dropsEliteMobsLoot

`dropsEliteMobsLoot` sets whether the Custom Boss will drop EliteMobs loot, excluding items in the `uniqueLootList`. This affects the loot that would drop from a normal Elite Mob and the loot shower coins. It is highly recommended that you disable this for trash mobs and reinforcement mobs.

Example:
```yml
dropsEliteMobsLoot: true
```

## dropsVanillaLoot

`dropsVanillaLoot` sets whether the Custom Boss will drop the vanilla loot usually associated to its vanilla mob type.

Example:
```yml
dropsVanillaLoot: true
```

## dropsRandomLoot

`dropsRandomLoot` sets whether the Custom Boss will drop procedurally generated loot from EliteMobs.

Example:
```yml
dropsRandomLoot: true
```

## trails

`trails` sets the type of trail that the Custom Boss have. These are a list, so multiple can be selected (and repeatedly) to craft unique effects. Trails can both be particles or items. Both particles and item names have to be pulled from the Spigot API - [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html) for items and [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) for trails.

Example:

```yml
trails:
- CLOUD
```

## onDamageMessages

`onDamageMessages` sets the message that the Boss Mob displays when they hit a player. This is a list, and the one used is randomized from the list.

Example:

```yml
onDamageMessages:
- "I hit you!"
```


## onDamagedMessages

`onDamagedMessages` sets the message that the Boss Mob displays when damaged by a player. This is a list, and the one used is randomized from the list.

Example:

```yml
onDamageMessages:
- "You hit me!"
```

## mountedEntity

`mountedEntity` allows the Custom Boss to mount an entity. Two types of values are allowed here:
* Entity types from the [spigot api](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) if you want your boss to mount a normal mob (example: `mountedEntity: BAT`)
* File names of custom bosses if you want your custom boss to mount another custom boss.

Example:

```yml
mountedEntity: balrog.yml
```

Regional bosses will share their leash with the entity they're mounting, meaning they'll both be dragged back to the spawn location if they exceed the distance allowed by their leash.

## announcementPriority

`announcementPriority` sets the priority level for the spawn/kill/escape announcements and allows or prevents the Custom Boss from being tracked by players. The accepted values are `0`, `1`, `2` and `3`, with the default being 1. You can [click here](https://github.com/MagmaGuy/EliteMobs/wiki/Announcement-Priority-System) for more details on how the Announcement Priority System works.

Here's an example of a boss that is trackable, is able to send spawn/death/escape messages on chat and on Discord:

```yml
announcementPriority: 3
```

**Note**: You will have to configure the spawnMessage, deathMessage/deathMessages, escapeMessage for chat and discord announcements and the locationMessage for the tracking feature if you wish to use the corresponding Announcement Priority level.

## followDistance

`followDistance`set the Minecraft follow distance attribute. This is used to set custom aggro distances. Note that this sometimes does not work properly for certain mob types due to inconsistencies with Minecraft AI, but it should work almost every time.

Example:

```yml
followDistance: 30
``` 

Sets a range of 30 blocks where if a player gets within that distance near the boss it will start chasing/attacking the player.

**Note:** The higher the followDistance, the more intensive on the CPU the boss becomes. Try to keep these reasonable and make sure you only use them when it matters.

## onDeathCommands

`onDeathCommands`sets the list of commands to run on custom boss death. The list supports the following placeholders: 
- `$level` for the level of the Elite Mob
- `$name` for the name of the Elite Mob
- `$chance=x$` for the chance of the command running
- `$players` for the players that killed the elite mob
- `$locationX`, `$locationY` and `$locationZ` for the x, y and z coordinates of the location where the boss died

***Please note that this probably doesn't work the way you assume it does!*** The `$players` placeholder will make the command run multiple times and each time it will replace the placeholder with the name of a player who damaged the Elite Mob. As an example:

```yml
onDeathCommands:
- "broadcast $players has killed $name! That was level $level!"
- "$chance=0.5$ What a kill!"
```

If Player1, Player2 and Player3 all damaged the boss before killing it, this is what the command output will be from console:

```
broadcast Player1 has killed CustomBossName! That was level X!
broadcast Player2 has killed CustomBossName! That was level X!
broadcast Player3 has killed CustomBossName! That was level X!
```

Additionally, there is a 50% chance that the following will also be output:

```
What a kill!
```

## onSpawnCommands
`onSpawnCommands` sets the list of commands to run on custom boss spawn. This feature has the same `$chance=x$` placeholder as the `onDeathCommands`.

Example:

```yml
onSpawnCommands:
- broadcast Boss has spawned!
```

## onCombatEnterCommands:
`onCombatEnterCommands` sets the list of commands to run when a custom boss enters combat. This feature has the same `$chance=x$` placeholder as the `onDeathCommands`.
```yml
onCombatEnterCommands:
- broadcast Boss has entered combat!
```

## onCombatLeaveCommands:
`onCombatLeaveCommands` sets the list of commands to run when a custom boss leaves combat. This feature has the same `$chance=x$` placeholder as the `onDeathCommands`.

```yml
onCombatLeaveCommands:
- broadcast Boss has left combat!
```

## disguise
`disguise` Allows you to use the Lib's Disguises plugin to disguise your custom boss as another type of entity or as a player. For more details, [click here](https://github.com/MagmaGuy/EliteMobs/wiki/LibsDisguises-&-Disguising-Custom-Bosses).

The main goal of this command is not to broadcast messages, but to allow admins to give specific non-elitemobs rewards to players for killing Elite Mobs.

## customModel

`customModel` Allows you to use Custom Models to disguise your custom boss as any Custom Model. [More info here.](https://github.com/MagmaGuy/EliteMobs/wiki/Custom-Models)

Example:

```yml
customModel: your_model
```

## frozen
`frozen`Lets you set whether the boss can move or not. Frozen bosses can still attack players, just not move. 
Example: 
```yml
frozen: true
```