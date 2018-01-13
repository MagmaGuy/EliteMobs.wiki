EliteMobs is designed to allow admins to customize the plugins as much has possible. In this page, you'll find detailed explanations regarding what each config option does.

# config.yml

`Allow aggressive EliteMobs: true`

Turning this off will disable all aggressive Elite Mobs regardless of other config options.


`Valid aggressive EliteMobs:`

`  Blaze: true`

`  CaveSpider: true`

`  Creeper: false`

`  Enderman: true`

`  Endermite: true`

`  IronGolem: true`

`  PigZombie: true`

`  PolarBear: true`

`  Silverfish: true`

`  Skeleton: true`

`  Spider: true`

`  Witch: true`

`  Zombie: true`

Turning off any of these options will prevent Elite Mobs of those mob types from appearing. Please note that Zombie variations and Skeleton variations (such as the Husk) will also be turned off by changing these options.

`Allow Passive EliteMobs: true`

Turning this off will disable all passive Elite Mobs regardless of other config options.


`Valid passive EliteMobs:`

`  Chicken: true`

`  Cow: true`

`  MushroomCow: true`

`  Pig: true`

`  Sheep: true`

Turning off any of these options will prevent Elite Mobs (or Super Mobs) of those mob types from appearing.


`Natural aggressive EliteMob spawning: true`

"Natural" means "not from mob spawners". This usually refers to mobs that spawn naturally around the world, although this also accepts mobs spawned through commands or by **any plugin **(intentionally, for compatibility reasons).


`Valid worlds:`

`  world: true`

`  world_nether: true`

`  world_the_end: true`


**The worlds you see here may vary depending on your server.** Turning off one of these will prevent Elite Mobs from spawning in them.


`Percentage (%) of aggressive mobs that get converted to EliteMobs when they spawn: 20`

This plugin does not spawn Elite Mobs. It listens to when Minecraft spawns mobs and then generates a number between 0 and 100 to see if the mob will become an Elite Mob. Changing this value changes the chance that the mob that just spawned will be turned into an Elite Mob. It is set to 20% by default, which means that about 20% of all mobs of that type in the server will be Elite Mobs. Make sure you use a number between 0-100 when setting this percentage.


`Aggressive mob stacking: true`

Stacking refers to how when two aggressive mobs are in close proximity they merge and form a higher level mob (adding their two levels together, if they have no level they are considered to be level 1).


`Aggressive mob stacking cap: 50`

This sets the maximum level that mobs can attain through stacking. Note that since the levels add up, if the limit is level 50, when two level 26 mobs are together they will not merge (because 26 + 26 = 52 and 52  > 50)


`Natural elite mob level cap: 200`

This sets the maximum level that mobs can spawn as. Note that the level of the mobs is determined by player gear, and that if the best gear is not high level enough players will never see this hard level cap.


`Stack aggressive spawner mobs: true`

Turning this off will prevent mobs spawned through mob spawners from stacking. **Warning!** While doing this prevents those mobs from having powers, keep in mind that mobs spawned through spawners will never drop Elite Mobs special loot (custom items or procedurally generated items). Mobs do drop the right amount of vanilla loot for their levels, which means that the fact they're elite mobs does not affect how efficient the mob farms are (you can even configure it to either nerf or boost the rewards). Additionally, making these mobs Elite Mobs will _drastically_ reduce server lag. **Before you change this, make sure you know what you're doing!**


`Stack aggressive natural mobs: true`

Turning this off will prevent mobs spawned naturally or through plugins (including this one!) from stacking. Before changing it, keep in mind that the stacking cap can be changed if that becomes an issue.


`Passive EliteMob stack amount: 50`

Passive mobs have a different stacking mechanic from aggressive mobs. By default, when 50 of these mobs are together, they merge together and create a Super mob. This mob has no special powers, but does drop proportionately more loot when harvested or killed (generates X times more eggs, X times more wool, X times more meat...). Changing this value changes how many of these mobs need to be together to form a super mob. **Warning!** Keep in mind that these mobs have to be somewhat close together, so try to pick a value that isn't too high or it might be impossible to reach due to suffocation.


`Aggressive EliteMobs can drop custom loot: true`

Disabling this option will prevent naturally spawned Elite Mobs from dropping items in loot.yml.


`Aggressive EliteMobs flat loot drop rate %: 25`

Flat loot rate refers to the base chance of dropping custom or procedurally generated loot. By default, there's a 25% base chance that a mob will drop special loot, which may then be compounded by the mob level.


`Aggressive EliteMobs drop rate % increase per mob level: 1`

This option changes the chance that a naturally spawned Elite Mob will drop special (custom or procedurally generated) loot. By default, a level 2 mob will have 2% increased chance of dropping items. A level 50 mob will have a 50% higher chance. If you are using the default 25% base drop rate, this means that a level 50 naturally spawned Elite Mob has a 75% chance to drop a special item. **Warning!** Players tend to be upset when they kill something that is really high level and it doesn't drop anything. If you think a 1% increase per level is too high, try using sub-1% chances such as 0.5 (aka 0.5%)!


`Use MMORPG colors for item ranks: true`

MMORPG colors refers to the rank-based colors you can see in the procedurally generated items. It follows the World of Warcraft rarity scale: gray - white - green - blue - purple - gold (orange).


`Use MMORPG colors for custom items: true`

See previous config option for what MMORPG colors are. This determines whether on not they apply for the items in the loot.yml file. Keep in mind that when it is true, it will override any custom colors you might've added to the items.


`Increase MMORPG color rank every X levels X=: 15`

This will determined how many enchantment or potion effect levels it takes for an item to change its rank color. This option will soon become deprecated as this will be handled automatically in the plugin.


`Prevent creepers from killing passive mobs: true`

This option is necessary due to the very high blast radius that creepers have. It has been observed that around level 200 creepers that explode around bedrock level can damage and even kill mobs in farms on the surface level. I strongly recommend leaving this one on, or disabling Elite Creepers altogether.


`Aggressive EliteMob life multiplier: 1.0`

A multiplier for the base health of Elite Mobs. Values between 0-0.99 (such as 0.5) will nerf the mob health (it's multiplicative, so as an example 20 health * 0.5 = 10 health). Values above 1 will boost the damage.


`Aggressive EliteMob damage multiplier: 1.0`

Exactly the same as the previous health multiplier, but for damage.


`Aggressive EliteMob default loot multiplier: 1.0`

Similar to the previous multiplier, this setting changes how much vanilla loot Elite Mobs will drop. By default, Elite Mobs will drop the base vanilla loot multiplied by their level. As such, if a zombie were to drop 1 rotten meat, but it happened to be a level 30 Elite Mob, it would drop 30 rotten meat. By changing this setting, you can make Elite Mobs drop either more or less than that.

`Drop multiplied default loot from aggressive elite mobs spawned in spawners: true`

This determines whether Elite Mobs spawned in mob spawners will drop multiplied loot. Essentially, if this is off, an Elite Mob will drop the exact same loot as any regular mob. **Warning!** This severely nerfs mob farms. That might be great or horrible depending on your objective.


`SuperCreeper explosion nerf multiplier: 1.0`

Similar to the other multipliers, this will nerf the creeper explosion radius (explosion damage is tied to the radius, so that nerfs it too). Values between 0 and 0.99 nerf the explosions (recommended), while values above 1 boost it (not recommended).


`Turn on visual effects for natural or plugin-spawned EliteMobs: true`

Turning this option off will disable the items and particles that float around the Elite Mobs which let players know what powers they have. These visual effects require very little power to run as to not kill TPS by using it, so there should be no reason to disable it unless you don't like the visuals. **Warning!** If you do disable this, I recommend enabling the scoreboards that display the powers Elite Mobs have, or you'll run into issues such as players not realizing that a mob is immune to fire damage or to arrows, making them lose a bunch of time and, quite possibly, their lives.


`Turn off visual effects for non-natural or non-plugin-spawned EliteMobs: true`

Turning this off will **enable** visual effects for mobs spawned in mob spawners. I don't recommend this because it tends to be a waste of processing power - most Elite Mobs that come out from mob spawners end up in mob farms or mob grinders, so there is no need for the powers to be displayed. Additionally, those mobs don't drop special loot, which makes hunting them a bit of a waste of time on that end.


`Turn on visual effects that indicate an attack is about to happen: true`

Certain powers have visual effects that telegraph that something is happening. That is the case with the ZombieNecronomicon power that spawns a rotating rune in the sky that shows that the zombie is in a summoning phase. **Warning!** Turning this off might make some powers unfair to fight against as players will have no idea that something special is happening.


`Use titles to warn players they are missing a permission: true`

Turning this off will make the plugin just use text to display permission missing messages to players. I just have titles by default because it's funnier.


`Show item rank on custom item drops: true`

This option displays the Elite Mobs item rank for custom items. This might be helpful for players to get an idea of the power and worth of an item. Disabling it will remove that info from items generated after that point.


`Use scoreboards (requires permission): false`

Scoreboards display the powers that a mob near a player has. Due to issues with OP permissions, this is a config option. **Warning!** You will also require the permission elitemobs.scoreboard to be able to see scoreboards. **Warning!** This option very frequently is in conflict with pretty much any plugin that uses scoreboard, resulting in the scoreboards switching multiple times per second. If you really want this to work, you might want to disable scoreboards for other plugins. I have no real way or intention to fully override other plugins' scoreboards to display mine. **Warning!** This option is very important if you've disabled all visual effects.