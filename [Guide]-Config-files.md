# EliteMobs comes with the recommended defaults installed by default. If you change things at random, odds are you'll only make the experience worse overall.

***EliteMobs is provided to all users with the recommended default settings. If you change things at random and then request support, there is a very strong chance that you will be told to reset your configuration files. Modifications to the plugin should be borne of playtesting and not of just guesswork.***


***

## Getting started

EliteMobs currently has a very large amount of configuration options as a result of the high demand for customizability. To make this wiki page as short as possible, I will explain the default values configuration files can have here so I don't have to reexplain it on every entry.

### `Boolean`

`Boolean` values are `true` or `false`. This is what they look like:

```yml
value1: true
value2: false
```

`Boolean`s only ever accept either `true` or `false` values. They are usually used to turn specific features on or off.


### `String`

`String` values are usually just normal text. It is highly recommended that you create `String` values between quotes, following this format:

```yml
value: "String"
```

While this is not always mandatory, it is mandatory for any string that contains color codes, especially if the first character starts with a color code. ***Color codes follow the in-game color code format*** meaning that `"&aTest`" would result in green text. The availability of colored text varies depending on the configuration setting. Check [this page](https://minecraft.gamepedia.com/Formatting_codes) for color codes.

<details>
<summary>Why?</summary>
Configuration strings can accept special characters such as `&`. If these special characters occupy the first character, such as in `value: "&aString"`, if the `String` is not between quotes the value will be wiped and the config option will be reset to its defaults. This is a limitation of the configuration system that Spigot uses.
</details>

### `Serialized Location`

`Serialized Location` is a specific type of String which looks like this:

```yml
location: world,1.0,2.0,3.0,4.0,5.0
```

These are used to store and configure locations. It follows this format: `worldName,X,Y,Z,PITCH,YAW`. Pitch and yaw just determine the direction that the player is looking at, and is implemented the same way Minecraft locations are.

### `Multiplier`

`Multiplier` values multiply plugin values by that number. These values should ***never*** be between quotes. Here's an example:

```yml
damageMultiplier: 1.0
```

In this case, the damage multiplier would be multiplied by 1, meaning that there is no change from the default value. If the `Multiplier` was `2.0`, the value would be multiplied by `2.0`. If it was `0.5`, it would be multiplied by `0.5`. For those not good with fractions, multiplying by `0.5` is the same as dividing by 2. `Multiplier` values should always be larger than 0 (`0.0001` is valid) and don't tend to have a higher ceiling.

### `Integer`

`Integer` values are just whole numbers. Example:

```yml
value: 10
```

The main thing about `Integer` values they must be whole numbers. This means that `10.1` is not valid.

### `Double`

`Double`s are irrational numbers. Example:

```yml
value: 10.01
```

`Double`s can also happen to be whole numbers like integers, like `10.0` or even represented as `10`.

### `String List`
`String List`s are lists of `String` values. These tend to be the hardest values to configure, as they require a very specific config format:

```yml
valuesList:
- "value,1"
- "value,2"
- "value,3"
```

Like with `String`s, it is recommended to keep the values between quotes. Each `String List` has its own format, so you'll have to find the specific format the one you're editing requires; however, globally, that is what the overall format should look like.


***

## config.yml

`config.yml` contains mostly random settings that couldn't comfortably fit elsewhere at the time of creating them. It is the config file most likely to see changes between versions.


```yml
defaultSpawnLocation: SERIALIZED LOCATION
```

Sets the default spawn location that is used by the Spawn teleport in the `/em` menu, specifically in the Teleports page.

```yml
Use permissions: BOOLEAN
```

Sets whether the server will use permissions or the permissionless mode. This setting should be set from in-game via the `/em setup` menu.

```yml
setupDone: BOOLEAN
```

Sets whether the 1-time setup is completed, which will determine whether or not OPs will be notified about it being completed or not upon logging in.

```yml
otherCommandsLeadToEMStatusMenu: BOOLEAN
```

Sets whether running player commands that have been replaced by the `/em` interface will open the `/em` interface. Highly recommended to set this to `true`.

```yml
emLeadsToStatusMenu: BOOLEAN
```

Sets whether the `/em` interface is enabled or not. Highly recommended to set this to `true`.

```yml
alwaysShowEliteMobNameTags: BOOLEAN
```

Sets whether Elite name tags will always be shown or will only be shown after an Elite enters combat for the first time.

```yml
superMobStackAmount: INTEGER
```

Sets how many passive mobs must be in close proximity of each other for them to stack and become a Super Mob.

```yml
preventEliteCreeperDamageToPassiveMobs: BOOLEAN
```

Sets whether Elite Creeper blasts can damage farmable passive mobs or not.

```yml
useTitlesForMissingPermissionMessages: BOOLEAN
```

Sets whether EliteMobs will display titles or text for showing a lack of permissions when attempting to run a command a player does not have the permissions for.

```yml
preventEliteMobConversionOfNamedMobs: BOOLEAN
```

Sets whether EliteMobs will prevent the conversion of named mobs to Elite Mobs. Setting this to false may be important if you have other plugins that modify mobs, as it is an easy way to make EliteMobs compatible with those plugins.

```yml
enableHighCompatibilityMode: BOOLEAN
```

Sets whether EliteMobs will convert mobs that spawn due to the CUSTOM spawn reason. Mobs may spawn with a CUSTOM spawn reason when another plugin spawns an entity, or when an entity is spawned through a command. If you are experiencing issues where EliteMobs is converting mobs from other plugins that it shouldn't, turn this on. If you are using commands or some plugin to create custom spawning logic (like in arenas), leave this set to false.

```yml
nightmareWorldSpawnBonus: MULTIPLIER
```

Sets the multiplier for the spawn bonus in nightmare worlds. Nightmare worlds are set in ValidWorlds.yml, and the feature consists in higher Elite spawn rates, shorter days and the inability to sleep at night.


***

## AdventurersGuild.yml

`AdventurersGuild.yml` contains config settings relevant to both the Adventurer's Guild Hub (the world), as well as settings relevant to the Adventurer's Guild rankup system.

`Add max health when unlocking higher guild ranks: BOOLEAN`

Sets whether the Prestige system health boost will be applied when ranking up in the Adventurer's Guild. Note: Requires at least Prestige 1 to start taking effect.

`Add critical chance when unlocking higher guild ranks: BOOLEAN`

Sets whether the Prestige system critical strike chance bonus will be applied when ranking up in the Adventurer's Guild. Note: Requires at least Prestige 2 to start taking effect.

`Add dodge chance when unlocking higher guild ranks: BOOLEAN`

Sets whether the Prestige system dodge chance bonus will be applied when ranking up in the Adventurer's Guild. Note: Requires at least Prestige 3 to start taking effect.

```yml
Adventurer's Guild world name: STRING
```

Name of the world which contains the Adventurer's Guild. Note: This will soon be replaced with a proper `Serialized Location` value.

```yml
Guild world coordinates: X,Y,Z,PITCH,YAW
```

Spawn location in the Adventurer's GUild world. Note: This will soon be replaced with a proper `Serialized Location` value.

```yml
Teleport players to the adventurers guild using /ag: BOOLEAN
```

Sets whether players will be teleported to the Adventurer's Guild Hub when running the /ag command. Note: This has no effect if the Adventurer's Guild world isn't installed.


```yml
adventurersGuildMenuName: STRING
```

Sets the name of the Adventurer's Guild Hub to be used in player displays. Note: Accepts color codes.

```yml
Prestige X rank Y: STRING
```

Sets the name of the rank for players to read in various in-game locations. Note: Accepts color codes. Note: You can't add more than what already exists!


```yml
Prestige X rank Y short placeholder: STRING
```

Sets the placeholder for the shortened version of the rank name. Note: This is the recommended placeholder for displaying ranks in chat or leaderboards.


```yml
limitLootBasedOnGuildTier: BOOLEAN
```

Sets whether the loot that players can obtain is limited by their guild rank. The formula is 10 tiers of loot by guild rank, meaning that rank 1 is limited to tiers 0-10, rank 2 is limited to tiers 0-20, tier 3 0-30, 4 0-40... ***Note: This is key feature of EliteMobs for progression, and setting it to `false`will cause a lot of issues with gear progression in your server. Make sure you think it through before changing it from `true`. ***This feature won't work as intended if you turn Soulbind off!***
<details>
<summary>Why?</summary>
Players are able to powerlevel (level up incredibly quickly) by simply sticking around with other high tier players and killing super high tier mobs with their help, then bypassing potentially hundreds of ranks worth of gear, and immediately completing all of the plugin's gear progression in quite possibly a single kill.
</detail>

```yml
lootLimiterMessage: STRING
```

Sets the message that will display in the action bar when a player kills a mob that would've looted better items if the player wasn't limited by the `limitLootBasedOnGuildTier` feature.

```yml
alwaysUseNpcsWhenAvailable: true
```

Sets whether players will be forced to use NPCs for things like shops. If set to `true`, running a command like `/em shop` will instead teleport the player to the Adventurer's Guild Hub world where they will be able to interact with NPCs for trading in gear (Note: there is a summon scroll for a merchant for players that wish to take the shop to them, but it is a cheap 1-time use item). Note: This is highly recommended for immersion and for letting players explore the Hub world for other features they might've missed, such as Quests.

```yml
onRankUpCommand: STRING LIST
```

Sets a list of commands to run when a player unlocks a new rank of the Adventurer's Guild. Here's an example format:

```yml
onRankUpCommand:
- "broadcast Congratulations to $player for unlocking the prestige $prestigeRank tier $activeRank rank!"
- "broadcast Very cool!"
```

This runs 2 broadcasts. Note: This accepts the following placeholders: `$player` for the player's name, `$prestigeRank` for the number of the current prestige tier and `$activeRank` for the number of the rank they just unlocked.

```yml
onPrestigeUpCommand: STRING LIST
```

Sets a list of commands to run when a player unlocks a prestige rank. This works in exactly the same way as `onRankUpCommand`, so check the option above.

```yml
dodgePrestige3Bonus: MULTIPLIER
dodgePrestige6Bonus: MULTIPLIER
dodgePrestige9Bonus: MULTIPLIER
critPrestige2Bonus: MULTIPLIER
critPrestige5Bonus: MULTIPLIER
critPrestige8Bonus: MULTIPLIER
healthPrestige1Bonus: MULTIPLIER
healthPrestige4Bonus: MULTIPLIER
healthPrestige7Bonus: MULTIPLIER
healthPrestige10Bonus: MULTIPLIER
```

Sets the various multipliers that will be used by the Prestige system when players rank up. Note: You can set how high the multipliers can go, but not when they activate in the Prestige system.

```yml
baseKillsForRankUp: INTEGER
```

Sets the base amount of mobs, on average, that a player must kill in order to afford to rank up in the Adventurer's Guild.

<details>
<summary>Details</summary>
This assumes that players are legitimately killing Elites at the highest unlocked tier and also doesn't take things such as the value of items looted into account. It is just a rough estimation, and if players insist in killing lower level mobs it will take significantly longer, as it should.
</details>

```yml
additionalKillsForRankUpPerTier: INTEGER
```

Sets the amount of mobs, on average, that is added to the base amount to unlock an Adventurer's Guild rank. Example: assuming a base of `100` adding `50` per tier, at tier 7 a player would have to kill `100 + 50 * 7 = 450` elites in order to rank up. Note: These are just high estimations, the real amount can be significantly lower as this doesn't take loot resale into account, only coins from the coin shower.


***

