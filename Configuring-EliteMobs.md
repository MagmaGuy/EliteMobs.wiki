EliteMobs is designed to allow admins to customize the plugins as much has possible. In this page, you'll find detailed explanations regarding what each config option does.

# config.yml
`Natural EliteMob spawning: true`

"Natural" means "not from mob spawners". This usually refers to mobs that spawn naturally around the world, although this also accepts mobs spawned through commands or by **any plugin **(intentionally, for compatibility reasons).


`Percentage of aggressive mobs that get converted to EliteMobs when they spawn: 20.0`

This plugin does not spawn Elite Mobs. It listens to when Minecraft spawns mobs and then generates a number between 0 and 100 to see if the mob will become an Elite Mob. Changing this value changes the chance that the mob that just spawned will be turned into an Elite Mob. It is set to 20% by default, which means that about 20% of all mobs of that type in the server will be Elite Mobs. Make sure you use a number between 0-100 when setting this percentage.


`Natural elite mob level cap: 200`

This sets the maximum level that mobs can spawn as. Note that the level of the mobs is determined by player gear, and that if the best gear is not high level enough players will never see this hard level cap.


`Aggressive mob stacking: true`

Stacking refers to how when two aggressive mobs are in close proximity they merge and form a higher level mob (adding their two levels together, if they have no level they are considered to be level 1).


`EliteMob stacking cap: 50`

This sets the maximum level that mobs can attain through stacking. Note that since the levels add up, if the limit is level 50, when two level 26 mobs are together they will not merge (because 26 + 26 = 52 and 52  > 50)


`Stack aggressive spawner mobs: true`

Turning this off will prevent mobs spawned through mob spawners from stacking. **Warning!** While doing this prevents those mobs from having powers, keep in mind that mobs spawned through spawners will never drop Elite Mobs special loot (custom items or procedurally generated items). Mobs do drop the right amount of vanilla loot for their levels, which means that the fact they're elite mobs does not affect how efficient the mob farms are (you can even configure it to either nerf or boost the rewards). Additionally, making these mobs Elite Mobs will _drastically_ reduce server lag. **Before you change this, make sure you know what you're doing!**


`Stack aggressive natural mobs: true`

Turning this off will prevent mobs spawned naturally or through plugins (including this one!) from stacking. Before changing it, keep in mind that the stacking cap can be changed if that becomes an issue.


SuperMob (passive EliteMobs) stack amount: 50

Passive mobs have a different stacking mechanic from aggressive mobs. By default, when 50 of these mobs are together, they merge together and create a Super mob. This mob has no special powers, but does drop proportionately more loot when harvested or killed (generates X times more eggs, X times more wool, X times more meat...). Changing this value changes how many of these mobs need to be together to form a super mob. **Warning!** Keep in mind that these mobs have to be somewhat close together, so try to pick a value that isn't too high or it might be impossible to reach due to suffocation.

`Enable plugin loot: true`

Disabling this disables all the special loot that this plugin does, such as Custom Loot, Unique Loot and Procedurally Generated loot.

`Elite Mobs can drop custom loot: true`

Disabling this option will prevent naturally spawned Elite Mobs from dropping items in loot.yml.


`EliteMob base percentual plugin item drop chance: 25.0`

Flat loot rate refers to the base chance of dropping custom or procedurally generated loot. By default, there's a 25% base chance that a mob will drop special loot, which may then be compounded by the mob level.


`EliteMob plugin item percentual drop chance increase per level: 1.0`

This option changes the chance that a naturally spawned Elite Mob will drop special (custom or procedurally generated) loot. By default, a level 2 mob will have 2% increased chance of dropping items. A level 50 mob will have a 50% higher chance. If you are using the default 25% base drop rate, this means that a level 50 naturally spawned Elite Mob has a 75% chance to drop a special item. **Warning!** Players tend to be upset when they kill something that is really high level and it doesn't drop anything. If you think a 1% increase per level is too high, try using sub-1% chances such as 0.5 (aka 0.5%)!


`Procedurally generated item weight: 29`

Sets the weighted chance for procedurally generated items to show up. You can read more about this in the wiki page about how elite mob drops work.

`Custom dynamic item weight: 70`

Sets the weighted chance for custom dynamic items to show up. You can read more about this in the wiki page about how elite mob drops work.

`Custom static item weight: 1`


Sets the weighted chance for custom static items to show up. You can read more about this in the wiki page about how elite mob drops work.


`Use MMORPG colors for item ranks: true`

MMORPG colors refers to the rank-based colors you can see in the procedurally generated items. It follows the World of Warcraft rarity scale: gray - white - green - blue - purple - gold (orange).


`Use MMORPG colors for custom items: true`

See previous config option for what MMORPG colors are. This determines whether on not they apply for the items in the loot.yml file. Keep in mind that when it is true, it will override any custom colors you might've added to the items.


`Prevent creepers from killing passive mobs: true`

This option is necessary due to the very high blast radius that creepers have. It has been observed that around level 200 creepers that explode around bedrock level can damage and even kill mobs in farms on the surface level. I strongly recommend leaving this one on, or disabling Elite Creepers altogether.


`EliteMob life multiplier: 1.0`

A multiplier for the base health of Elite Mobs. Values between 0-0.99 (such as 0.5) will nerf the mob health (it's multiplicative, so as an example 20 health * 0.5 = 10 health). Values above 1 will boost the damage.


`EliteMob damage multiplier: 1.0`

Exactly the same as the previous health multiplier, but for damage.


`EliteMob default loot multiplier: 1.0`

Similar to the previous multiplier, this setting changes how much vanilla loot Elite Mobs will drop. By default, Elite Mobs will drop the base vanilla loot multiplied by their level. As such, if a zombie were to drop 1 rotten meat, but it happened to be a level 30 Elite Mob, it would drop 30 rotten meat. By changing this setting, you can make Elite Mobs drop either more or less than that.

`Drop multiplied default loot from elite mobs spawned in spawners: true`

This determines whether Elite Mobs spawned in mob spawners will drop multiplied loot. Essentially, if this is off, an Elite Mob will drop the exact same loot as any regular mob. **Warning!** This severely nerfs mob farms. That might be great or horrible depending on your objective.


`SuperCreeper explosion nerf multiplier: 1.0`

Similar to the other multipliers, this will nerf the creeper explosion radius (explosion damage is tied to the radius, so that nerfs it too). Values between 0 and 0.99 nerf the explosions (recommended), while values above 1 boost it (not recommended).


`Turn on visual effects for natural or plugin-spawned EliteMobs: true`

Turning this option off will disable the items and particles that float around the Elite Mobs which let players know what powers they have. These visual effects require very little power to run as to not kill TPS by using it, so there should be no reason to disable it unless you don't like the visuals. **Warning!** If you do disable this, I recommend enabling the scoreboards that display the powers Elite Mobs have, or you'll run into issues such as players not realizing that a mob is immune to fire damage or to arrows, making them lose a bunch of time and, quite possibly, their lives.


`Dangerous! Turn off visual effects for non-natural or non-plugin-spawned EliteMobs: true`

Turning this off will **enable** visual effects for mobs spawned in mob spawners. I don't recommend this because it tends to be a waste of processing power - most Elite Mobs that come out from mob spawners end up in mob farms or mob grinders, so there is no need for the powers to be displayed. Additionally, those mobs don't drop special loot, which makes hunting them a bit of a waste of time on that end.


`Turn on visual effects that indicate an attack is about to happen: true`

Certain powers have visual effects that telegraph that something is happening. That is the case with the ZombieNecronomicon power that spawns a rotating rune in the sky that shows that the zombie is in a summoning phase. **Warning!** Turning this off might make some powers unfair to fight against as players will have no idea that something special is happening.


`Use titles to warn players they are missing a permission: true`

Turning this off will make the plugin just use text to display permission missing messages to players. I just have titles by default because it's funnier.


`Use scoreboards (requires permission): false`

Scoreboards display the powers that a mob near a player has. Due to issues with OP permissions, this is a config option. **Warning!** You will also require the permission elitemobs.scoreboard to be able to see scoreboards. **Warning!** This option very frequently is in conflict with pretty much any plugin that uses scoreboard, resulting in the scoreboards switching multiple times per second. If you really want this to work, you might want to disable scoreboards for other plugins. I have no real way or intention to fully override other plugins' scoreboards to display mine. **Warning!** This option is very important if you've disabled all visual effects.


`Elite Mobs wear armor: true`

Allows Elite Mobs to wear armors to represent their toughness. Their armor is never dropped.


`Elite Mobs wear helmets: true`

Disabling this will prevent Elite Mobs from wearing helmets, which will in some cases make them die from sunlight.


`Dangerous! Always show Elite Mob nametags: true`

Disabling this makes nametags only appear in a certain range around players. The reason why it's dangerous is because the range-based nametag system uses far more resources than the normal permanent display. This also makes elite mob hunting more difficult.


`Nametag display range: 10`

Sets the range at which the nametags will show up if the previous option is set to false. Keep in mind that once these nametags show up, they will not go away until the entity is dead. This is to prevent making this option even more resource-intensive than it already is.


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
  IronGolem: true
  PigZombie: true
  PolarBear: true
  Silverfish: true
  Skeleton: true
  Spider: true
  Witch: true
  Zombie: true
```
Turning off any of these options will prevent Elite Mobs of those mob types from appearing. Please note that Zombie variations and Skeleton variations (such as the Husk) will also be turned off by changing these options.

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


# ValidWorlds.yml

```
Valid worlds:
  world: true
  world_nether: true
  world_the_end: true
```

**The worlds you see here may vary depending on your server.** Turning off one of these will prevent Elite Mobs from spawning in them.

# EconomySettings.yml

`Enable economy: true`

Enables or disables all aspects of the built-in economy system.

`Item resale value (percentage): 5`

Sets the worth of the items players sell to stores compared to their purchase value.

`Tier price progression: 20`

Sets the price progression for items relative to their power. Be careful when changing this.

```
Procedurally Generated Loot:
  Lowest simulated elite mob level loot: 1
  Highest simulated elite mob level loot: 100
Custom Loot:
  Lowest simulated elite mob level loot: 1
  Highest simulated elite mob level loot: 100
```

`Currency name: Elite Coins`

Sets the currency name. This affects the name that shows up in item lore.

`Shop name: EliteMobs Shop`

Sets the name of the shop at /elitemobs shop. Has to be unique.

`Custom shop name: EliteMobs Custom Shop`

Sets the name of the shop at /elitemobs customshop. Has to be unique.

`Reroll button location for EliteMobs Shops: 4`

Sets the slot for the reroll button in the EliteMobs shops.

```
Valid chest slots for EliteMobs Shop:
- 9
- 10
- 11
- 12
- 13
- 14
- 15
- 16
- 17
- 18
- 19
- 20
- 21
- 22
- 23
- 24
- 25
- 26
- 27
- 28
- 29
- 30
- 31
- 32
- 33
- 34
- 35
- 36
- 37
- 38
- 39
- 40
- 41
- 42
- 43
- 44
- 45
- 46
- 47
- 48
- 49
- 50
- 51
- 52
- 53
Valid chest slots for EliteMobs Custom Shop:
- 9
- 10
- 11
- 12
- 13
- 14
- 15
- 16
- 17
- 18
- 19
- 20
- 21
- 22
- 23
- 24
- 25
- 26
- 27
- 28
- 29
- 30
- 31
- 32
- 33
- 34
- 35
- 36
- 37
- 38
- 39
- 40
- 41
- 42
- 43
- 44
- 45
- 46
- 47
- 48
- 49
- 50
- 51
- 52
- 53
```

Sets the chest slots that get populated with procedurally generated and custom loot.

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
```

Enables the SmallTreasureGoblin event.

```
Small treasure goblin event announcement text: "&7&m-----------------------------------------------------\n\
  &7[&aEvent&7] &fA &ctreasure goblin &fhas appeared in&c $world &fat&c $location\
  \ \n &fMake sure to take a hunting party with you!\n&7&m-----------------------------------------------------"
Small treasure goblin killed by players message: A Treasure Goblin has been slain
  by $player!
Small treasure goblin nondescript death message: A Treasure Goblin has been slain!
```

Sets the messages sent to players on the server related to the Treasure Goblin event. The nondescript death message is met when the plugin can't determine why the smalltreasuregoblin died (could be on his own or caused by another plugin or a non-player entity).

`Treasure goblin extra loot drop amount: 10`

Sets the reward for slaying the Treasure Goblins.

# ItemsCustomLootList.yml

I won't list the defaults here, but this is where you place your Custom Items of your own creation.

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