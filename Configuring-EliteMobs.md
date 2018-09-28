EliteMobs is designed to allow admins to customize the plugins as much has possible. In this page, you'll find detailed explanations regarding what each config option does.

# config.yml
`Always show Elite Mob nametags: true` - Toggles between always showing EliteMob levels versus only showing them when a player is close enough

`SuperMob (passive EliteMobs) stack amount: 50` - Amount after which passive mobs in a radius marge to form a super mob

`Use MMORPG colors for item ranks: true` - Toggles using WoW-style item rarity colors for custom items and procedurally generated items to show their rarity

`Prevent creepers from killing passive mobs: true` - This prevents Elite Creepers from killing farm animals, which can be a problematic thing for really high level creepers with a very large blast radius.

`Use titles to warn players they are missing a permission: true` - Toggles between using titles and chat messages to warn players when they're missing a permission to complete a command.

`Use scoreboards to display mob powers using permissions: false` - Toggles showing nearby Elite Mob powers in a scoreboard. Further requires a permission node to show it to players. Not recommended for uses outside of testing due to how many plugins already use scoreboards.

`Hide enchantment attributes on plugin-generated items: false` - Toggles showing item attributes.

`Prevent item pickup from all aggressive mobs: false` - Prevents all mobs (not just Elite Mobs) from picking items up.

`Make aggressive named mobs unable to become Elite Mobs: true` - Prevents mobs that spawn with a custom name from becoming Elite Mobs (for better compatibility with other plugins)

`Prevent Minecraft living entity mount exploit for Elite Mobs: true` - Prevents an exploit whereby players can force mobs to sit still by placing boats/minecarts around themselves and getting mobs to sit in them.

`Strict spawning rules mode for better compatibility with other plugins: false` - Enabling this makes it so no mobs spawned by plugins or commands are eligible to become Elite Mobs. Enable for enhanced compatibility with mythicmobs, infernalmobs and other such plugins.

`Prevent tower exploit: true` - Makes it so Elite Mobs damaged by a player standing on a 1x1 tower or flying will not drop special items

`Prevent dark room spawner exploit: true` - Makes it so Elite Mobs trapped in a 1x1 pit or similar will not drop special items. This is to prevent farming high level items from dark room spawners.

***

# ValidMobs.yml

`Allow aggressive EliteMobs: true`
Turning this off will disable all Elite Mobs regardless of other config options.

```
Valid aggressive EliteMobs:
  Blaze: true
  CaveSpider: true
  Creeper: true
  Enderman: true
  Endermite: true
  Husk: true
  IronGolem: true
  PigZombie: true
  PolarBear: true
  Silverfish: true
  Stray: true
  Skeleton: true
  WitherSkeleton: true
  Spider: true
  Vex: true
  Vindicator: true
  Witch: true
  Zombie: true
```
Turning off any of these options will prevent Elite Mobs of those mob types from appearing.

`Allow Passive EliteMobs: true`

Turning this off will disable all passive Elite Mobs regardless of other config options.

```
Valid passive EliteMobs:
  Chicken: true
  Cow: true
  MushroomCow: true
  Pig: true
  Sheep: true
```

Turning off any of these options will prevent Super Mobs of those mob types from appearing.

***

# ValidWorlds.yml

```
Valid worlds:
  world: true
  world_nether: true
  world_the_end: true
```

**The worlds you see here may vary depending on your server.** Turning off one of these will prevent Elite Mobs from spawning in them.

***

# EconomySettings.yml

`Enable economy: true` - Enables or disables all aspects of the built-in economy system.

`Item resale value (percentage): 5` - Sets the worth of the items players sell to stores compared to their purchase value. If you don't keep it low, players will be able to accrue massive amounts of currency very quickly.

```
Procedurally Generated Loot:
  Lowest simulated elite mob level loot: 1
  Highest simulated elite mob level loot: 250
```
Sets contents of the `/em shop` shop. Each item in it is a simulated from the level range set here. In this case, the lowest possible simulated level is a level 1 mob's loot, and the highest is a level 250 mob's loot.

`Currency name: Elite Coins` - Sets the currency name. This affects the name that shows up in item lore.

`Shop name: EliteMobs Shop`- Sets the name of the shop at /elitemobs shop. Has to be unique.

`Custom shop name: EliteMobs Custom Shop` - Sets the name of the shop at /elitemobs customshop. Has to be unique.

`Reroll button location for EliteMobs Shops: 4` - Sets the slot for the reroll button in the EliteMobs shops.

```
Valid chest slots for EliteMobs Shop: (...)
Valid chest slots for EliteMobs Custom Shop: (...)
```

Sets the chest slots that get populated with procedurally generated and custom loot.

```
Material worth: (...)
Enchantment worth: (...)
Potion effect worth: (...)
``` 
Sets the worth of these attributes, affecting the total item worth and resale value.

# events.yml

`Enable events: true`

Turning this off prevents all event-related mechanics.

```
Minimum amount of online players for event to trigger: 2
Maximum amount of online players after which the event frequency won't increase: 100
```

Sets how many players have to be present for the event counter to tick down, and the upper limit after which the amount of players will no longer shorten the time it takes for an event to occur.

```
Minimum event frequency (minutes): 45
Maximum event frequency (minutes): 10
```

Sets the minimum and maximum event frequency. The minimum event frequency is used when the minimum amount of online players for events to trigger is met, same thing for the maximum but with the maximum amount of players instead. Time scales linearly between the minimum and maximum player amounts based on the player count.

```
Enabled events:
  Small treasure goblin: true
  Dead moon: true
```
Enables or disables events

`Name of mob in Treasure Goblin events:` - Changes the in-game name of the Treasure Goblin

```
Small treasure goblin event announcement text: "&7&m-----------------------------------------------------\n\
  &7[&aEvent&7] &fA &ctreasure goblin &fhas appeared in&c $world &fat&c $location\
  \ \n &fMake sure to take a hunting party with you!\n&7&m-----------------------------------------------------"
Small treasure goblin killed by players message: A Treasure Goblin has been slain
  by $player!
Small treasure goblin nondescript death message: A Treasure Goblin has been slain!
```
Sets the messages sent to players on the server related to the Treasure Goblin event. The nondescript death message is met when the plugin can't determine why the smalltreasuregoblin died (could be on his own or caused by another plugin or a non-player entity).

```
Dead Moon event announcement text: 
Dead Moon names:
```

Same as for the smalltreasuregoblin event

`Treasure goblin extra loot drop amount: 10` - Sets the reward for slaying the Treasure Goblins.

`Event weight` - Determines the individual weight of the events. Higher weights means higher frequency. Weights are relative to the weights of everything else.

`Time before boss mob escapes the map`- Determines how much time, in minutes, passes before the boss mob "escapes" the map

`Message for when boss mobs gets culled` - Changes the message broadcasted when a boss mob escapes the map

`Number of hits before spirit walk gets activated` - Determines the amount of hits needed before the spirit walk power gets triggered. This power is an anti-exploit feature that checks if the mob is dealing any damage to player while getting damaged. If it does not deal any damage within a certain number of times it gets hit, it spirit walks away to try to get to a better position, avoiding pit traps and 1x1 tower exploits.

```
Time interval between zombie king flamethrower attacks:
Time interval between zombie king unholy smite attacks:
Time interval between zombie king minion summons:
Time interval between treasure goblin gold shotgun shots:
Time interval between treasure goblin radial explosions:
```
Determine the cooldown, in seconds, for these powers.

```
Kraken on fish chance:
Balrog chance on mine:
Fae chance on chop:
```
Determines the odds of triggering this event based on the associated action. Fish events are triggered by fishing, mining events only account for ores mined and chop includes chopping any type of wood log.

```
Name of mob in Kraken event:
Name of mob in Balrog event:
Name of mob in Fae event:
```
Changes the names of the mobs in the respective events.

# ItemsCustomLootList.yml

I won't list the defaults here, but this is where you place your Custom Items of your own creation. You can use the webapp over at [https://magmaguy.com/EliteMobs_Webapp.html](https://magmaguy.com/EliteMobs_Webapp.html)

***

# ItemsCustomLootSettings.yml

```
Show potion effects on lore: true
Show item value on lore: true
```

Various settings to customize lore display.

`Prevent players from placing pleaceable Elite custom items: true`

Prevents players from placing placeable Elite Custom Items such as block, doors, anvils, so on. If these items are placed, once picked back up they'll no longer have any special properties.

```
Lore structure: |-
  $potionEffect
  &m----------------------
  $customLore
  $itemValue
  &m----------------------
```

Sets the format for the custom lore. Allows admins to add new lines, remove lines, change the order of the lore, so on. the `$value` are placeholders for what the lore will contain.


```
Default potion effect duration (seconds, on hit):
  ABSORPTION: 2
  BLINDNESS: 5
  CONFUSION: 10
  DAMAGE_RESISTANCE: 30
  FAST_DIGGING: 30
  FIRE_RESISTANCE: 15
  GLOWING: 60
  HEALTH_BOOST: 90
  HUNGER: 30
  INCREASE_DAMAGE: 30
  INVISIBILITY: 3
  LEVITATION: 10
  LUCK: 5
  NIGHT_VISION: 30
  POISON: 20
  REGENERATION: 20
  SLOW: 15
  SLOW_DIGGING: 10
  SPEED: 30
  UNLUCK: 30
  WATER_BREATHING: 30
  WEAKNESS: 15
  WITHER: 15
```

Sets the default duration of potion effects to potion effects that are applied on hit. Instant potion effects (harm, heal, etc.) are not featured here as attempting to set a non-1 tick duration results in undesired behavior.

# ItemsProceduralSettings

`Drop procedurally generated items on Elite Mob death: true`

Disabling this disables all procedurally generated related mechanics.


`Mob level to item rank multiplier: 0.5`

This affects the power of the items that Elite Mobs drop, not only for procedurally generated items but for all drops.


`Monitor procedurally generated items on console: false`

Outputs the procedurally generated loot to console. Good if you're trying to get a feel for how powerful the items players are looting are.

```
Item source (mob) (line 1): Looted from a level $level Elite $mob
Item source (shop) (line 1): Purchased from a store
Item worth (line 2): Worth $worth $currencyName
Item resale worth (line 2): $resale $currencyName resale value
Elite Mobs drop (line 3): Elite Mobs drop
Lore structure: "§m----------------------\n $line1 \n $line2 \n $line3 \n§m----------------------"
```

Various item appearance customization settings with placeholder values.


**I won't list the rest of the settings here, as they are simply lists of values that define all the features procedurally generated loot can have and are very, very straightforward.**

***

# ItemsUnique

`Enable unique items: true`

Disabling this disables all mechanics related to Unique Items.


`Enable Mob Hunting set: true`

Allows the Mob Hunting set to drop from Elite Mobs.


`EliteMob percentual spawn chance increase per hunting set item: 10`

The Elite Mob hunting set's unique mechanic is that wearing it increases the percentage of Elite Mobs that appear around players. This setting determines by what percentage Elite Mob spawning is increased with each piece of worn Elite Mob Hunting armor (or bow).

**Not listed here: Customization options for the Elite Mob hunting set. These work roughly the same way as Custom Loot.**


# MobPowers.yml

```
Powers:
  Minor Powers:
    AttackArrow: true
    AttackBlinding: true
    AttackConfusing: true
    AttackFire: true
    AttackFireball: true
    AttackFreeze: true
    AttackGravity: true
    AttackPoison: true
    AttackPush: true
    AttackWeakness: true
    AttackWeb: true
    AttackWither: true
    BonusLoot: true
    DoubleDamage: true
    DoubleHealth: true
    InvulnerabilityArrow: true
    InvulnerabilityFallDamage: true
    InvulnerabilityFire: true
    InvulnerabilityKnockback: true
    MovementSpeed: true
    Invisibility: true
    Taunt: true
  Major Powers:
    ZombieFriends: true
    ZombieNecronomicon: true
    ZombieTeamRocket: true
    ZombieParents: true
```

Setting these values to false will toggle powers that Elite Mobs have off.


# playerCache.yml

This is not a config file, it simply stores the UUID of offline players so it can be used to give the player name of offline players in the /elitemobs cointop list.


# playerMoneyData.yml

This is not a config file, it simply stores the amount of money all players have. Only players that have had elitemobs transactions will have entries there (so not all online players might have an entry).


# translation.yml

I won't list the values here, but it allows you to customize and translate hopefully all aspects of the plugin. Most options should be compatible with color codes. If something is missing from the translation file, or if color codes are not working for some setting, let me know so I can fix it.