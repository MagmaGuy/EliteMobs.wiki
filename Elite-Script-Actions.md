- [Actions](#actions)
  * [Shared attributes](#shared-attributes)
  * [Action types](#action-types)
    + [ACTION_BAR_MESSAGE](#action_bar_message)
    + [BOSS_BAR_MESSAGE](#boss_bar_message)
    + [DAMAGE](#damage)
    + [MAKE_INVULNERABLE](#make_invulnerable)
    + [MODIFY_DAMAGE](#modify_damage)
    + [MESSAGE](#message)
    + [PLACE_BLOCK](#place_block)
    + [PLAY_ANIMATION](#play_animation)
    + [PLAY_SOUND](#play_sound)
    + [POTION_EFFECT](#potion_effect)
    + [PUSH](#push)
    + [RUN_COMMAND_AS_CONSOLE](#run_command_as_console)
    + [RUN_COMMAND_AS_PLAYER](#run_command_as_player)
    + [RUN_SCRIPT](#run_script)
    + [SET_MOB_AI](#set_mob_ai)
    + [SET_MOB_AWARE](#set_mob_aware)
    + [SET_ON_FIRE](#set_on_fire)
    + [SET_TIME](#set_time)
    + [SET_WEATHER](#set_weather)
    + [SPAWN_FIREWORKS](#spawn_fireworks)
    + [STRIKE_LIGHTNING](#strike_lightning)
    + [SPAWN_FALLING_BLOCK](#spawn_falling_block)
    + [SPAWN_PARTICLE](#spawn_particle)
    + [SUMMON_REINFORCEMENT](#summon_reinforcement)
    + [TAG](#tag)
    + [TELEPORT](#teleport)
    + [TITLE_MESSAGE](#title_message)
    + [UNTAG](#untag)
    + [VISUAL_FREEZE](#visual_freeze)
- [Multiple actions](#multiple-actions)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# Actions

Actions are at the core of the script. These determine what the script does and allows you to set custom intervals.

Actions always start with the type of action you are going to do. Different action types serve different functions. Additionally, all actions have a target or targets. Actions can also have a wait timer, to make sure that they things happen at customizable delays. Finally, actions can also have several other fields specific to the action type.

<div align="center">

## Shared attributes

| Values | Details | Special |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ❌ |
| `wait` | Sets the amount of time to wait (ticks) before running actions | ❌ |
| `repeatEvery` | Sets the actions to repeat every set amount of ticks | ❌ |
| `times` | Sets the amount of times an action will happen for | Requires `repeatEvery` |
| `scripts` | Sets the scripts that will run at the end of the action | ❌ |
| `onlyRunOneScript` | Picks one of the `scripts` at random and only runs that one. | ❌ |

</div>

## Action types

<div align="center">

### ACTION_BAR_MESSAGE

Sets the action bar message for the targets.

| Values | Details | Mandatory | Special |
|-|:-:|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ | ❌ |
| `sValue` | Message | ✅ | Can use color codes with `&` |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: ACTION_BAR_MESSAGE
      Target: 
        targetType: NEARBY_PLAYERS
        range: 10
      sValue: "&2Hello World!"
```

</div>

Will set the action bar to say Hello World to a direct target.
</details>

</div>

***

<div align="center">

### BOSS_BAR_MESSAGE

Adds a bossbar to the target(s).

| Values | Details | Mandatory | Special |
|-|:-:|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ | ❌ |
| `sValue` | Message | ✅ | Can use color codes with `&` |
| `duration` | Duration of the boss bar in ticks | ✅ | ❌ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: BOSS_BAR_MESSAGE
      Target: 
        targetType: NEARBY_PLAYERS
        range: 10
      duration: 120
      sValue: "&2Hello World!"
```

</div>

Will set a boss bar saying Hello World to a direct target for 1 second.

</details>

</div>

***

<div align="center">

### DAMAGE

This is how you can damage entities as other entities.

*Note: this natively uses the EliteMobs damage system! This means that you will see the normal elite armor reduction from strikes. More on this in the multipliers section.*

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `multiplier` | Damage multiplier | ✅ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: DAMAGE
      Target: 
        targetType: NEARBY_PLAYERS
        range: 10
      multiplier: 0.5
```

</div>

  Sets the damage to be half the amount of base damage the boss would deal to the player, taking damage reductions into account.
</details>

</div>

#### multiplier

Sets the damage multiplier of the boss for the effect.

**Important**: in order to make powers scale easily and automatically, damage is applied by having the boss hit the player once and multiplying the base damage of the boss with the multiplier.

This means that a multiplier of 1.0 is the same as a normal hit from the boss. 2.0 is a hit 2x the normal strength, and 0.5 is 50% as hard.

***

<div align="center">

### MAKE_INVULNERABLE

Makes a target invulnerable.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `invulnerable` | Sets if the boss is invulnerable | ✅ |
| `duration` | Sets the duration of the invulnerability (ticks) | ❌ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: MAKE_INVULNERABLE
      Target:
        targetType: SELF
      duration: 60
```

</div>

Makes a boss invulnerable for 60 ticks (3 seconds).
</details>

</div>

***

<div align="center">

### MODIFY_DAMAGE

Modifies the damage dealt to a boss or dealt to players by that boss. This is a special action with a few special requirements.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `multiplier` | Damage multiplier. | ✅ |

This action is special and must be in a script that has an event listener for a damage event. The following are valid damage events: `EliteMobDamagedByEliteMobEvent`, `EliteMobDamagedByPlayerEvent`, `EliteMobDamagedEvent` for events that reduce damage dealt to the boss and `PlayerDamagedByEliteMobEvent` for events that reduce damage dealt to players.

It is highly recommended that you learn how the `hasTag` condition works in order to best use this action. When used correctly, it is possible to make the boss temporarily resist or be weaker to damage, and this can be associated to player buffs, boss location or many other factors.

<details>
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobDamagedByPlayerEvent
    Actions:
    - action: MODIFY_DAMAGE
      multiplier: 2.0
      Conditions:
        hasTags:
        - "CoolPlayer"
        Target:
          targetType: DIRECT_TARGET
```

</div>

Increases the damage dealt to the boss by the players by 2x, but only if the player has a tag called "CoolPlayer"
</details>

</div>

***

<div align="center">

### MESSAGE

Sends a message to the target(s).

| Values | Details | Mandatory | Special |
|-|:-:|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ | ❌ |
| `sValue` | Message | ✅ | Can use color codes with `&` |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: MESSAGE
      Target: 
        targetType: NEARBY_PLAYERS
        range: 10
      sValue: "&2Hello World!"
```

</div>

Will send a message to all online players.

</details>

</div>

***

<div align="center">

### PLACE_BLOCK

Places a block at the target location(s) for the duration.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `material` | Material of the block, [full list here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) | ✅ |
| `duration` | Duration of effect, in ticks | ❌ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Zone:
      shape: DOME
      radius: 3
      Target:
        targetType: SELF
    Actions:
    - action: PLACE_BLOCK
      Target:
        targetType: ZONE_FULL
      duration: 120
      material: GLASS
```

</div>

Places lava down at the Direct Target's location for 1 second.
</details>

</div>

*Note: If no duration is defined, the block placement is permanent.*

***

<div align="center">

### PLAY_ANIMATION

Plays the specified animation for a Custom Model using Model Engine. Requires Model Engine and a valid Custom Model to be on the target that runs the animation.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `sValue` | Sets the name of the animation| ✅ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Actions:
    - action: PLAY_ANIMATION
      Target:
        targetType: SELF
      sValue: "fortnite_dance"
```

</div>

Sets the boss to play the fortnite_dance animation. Requires the server to have Model Engine, the boss to have a custom disguise and the custom disguise to have an animation called "fortnite_dance".
</details>

</div>

***

<div align="center">

### PLAY_SOUND

Plays an in-game sound.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `sValue` | Sets the name of the sound to be played | ✅ |

[Here's a handy list of all Minecraft sounds!](https://www.digminecraft.com/lists/sound_list_pc.php) Remember that this can also play custom sounds from resource packs.

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: PLAY_SOUND
      Target:
        targeType: SELF
      sValue: minecraft:block.bell.resonate
```

</div>

Plays the resonate sound from Minecraft bells at the boss location
</details>

</div>

***

<div align="center">

### POTION_EFFECT

Applies a specific potion effect to the target(s).

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `potionEffectType` | Effect type, [valid list is here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html) | ✅ |
| `amplifier` | Potion effect level (starts at 0) | ✅ |
| `duration` | Duration of the effect (ticks) | ✅ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: POTION_EFFECT
      Target: 
        targetType: NEARBY_PLAYERS
        range: 10
      potionEffectType: LEVITATION
      amplifier: 1
      duration: 40
```

</div>

This adds a level 1 slowness potion effect to a direct entity for 1 second (20 ticks).
</details>

</div>

***

<div align="center">

### PUSH

Pushes a target by a set vector.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `vValue` | Sets vector of the velocity that will be applied | ✅ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: PUSH
      wait: 3
      Target: 
        targetType: NEARBY_PLAYERS
        range: 10
      vValue: 0,0.3,0
      times: 30
      repeatEvery: 10
```

</div>

Sets the boss to jump indefinitely.
</details>

</div>

#### vector

Vectors are defined by `vValue: x,y,z`. As an example, if you want the target to be pushed upwards, you can do `vValue: 0,0.3,0`.

***

<div align="center">

### RUN_COMMAND_AS_CONSOLE

Runs a command as console.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `sValue` | Command that will be run | ✅ |

**Note: there are placeholders available! Check RUN_COMMAND_AS_PLAYER, they're the same**

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: RUN_COMMAND_AS_CONSOLE
      Target:
        targetType: NEARBY_PLAYERS
        range: 10
      sValue: broadcast Hello $bossName my name is $playerName. What is your level? $bossName my level is $bossLevel.
```

</div>

Makes console broadcast the message "Hello world!"
</details> 

</div>

***

<div align="center">

### RUN_COMMAND_AS_PLAYER

Runs a command as a player. Requires the target to be players.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `sValue` | Command that will be run | ✅ |

**Note: RUN_COMMAND_AS_PLAYER and RUN_COMMAND_AS_CONSOLE use the following placeholders:**

| Placeholder | Details | Special |
|-|:-:|:-:|
| `$playerName` | Display name of the player | Target must be player |
| `$playerX` | Player's X location | Target must be player |
| `$playerY` | Player's Y location | Target must be player |
| `$playerZ` | Player's Z location | Target must be player |
| `$bossName` | Display name of the player | Target must be player |
| `$bossX` | Boss' X location | ❌ |
| `$bossY` | Boss' Y location | ❌ |
| `$bossZ` | Boss' Z location | ❌ |
| `$bossLevel` | Level of the boss | ❌ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: RUN_COMMAND_AS_PLAYER
      Target:
        targetType: NEARBY_PLAYERS
        range: 10
      sValue: say Hello $bossName my name is $playerName. What is your level? $bossName my level is $bossLevel.
```

</div>

Makes the player run the say command with Hello world!, meaning they just say "Hello world!"

</details>

</div>

***


<div align="center">

### RUN_SCRIPT

This simply runs the scripts defined in `scripts`. Any action can do this, this action only exists as a convenience action for when you just want to do that.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `scripts` | Scripts that will be run | ✅ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: RUN_SCRIPT
      scripts:
      - Example1
      - Example2
  Example1:
    Actions:
    - action: DAMAGE
      Target:
        targetType: NEARBY_PLAYERS
        range: 10
      multiplier: 0.5
  Example2:
    Actions:
    - action: MESSAGE
      Target: 
        targetType: DIRECT_TARGET
      sValue: "&2Gotcha back!"
```

</div>

When an elite gets damaged, runs ScriptRunner, which runs Example1 and Example2.
</details>

</div>

***


<div align="center">

### SET_MOB_AI

Sets if the mob has AI. In Minecraft, mobs with no AI will not move and will not attack. They can still get damaged, but damaging them will not result in them getting knocked back.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `bValue` | Sets whether the boss has AI | ✅ |
| `duration` | Sets the of the value set (ticks) | ❌ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: SET_MOB_AI
      Target:
        targetType: SELF
      bValue: false
      duration: 40
```

</div>

Sets the boss to not have AI for 2 seconds.
</details>

</div>

***

<div align="center">

### SET_MOB_AWARE

Sets if the mob is aware. In Minecraft, mobs that are not aware will not move to new locations and will not attack. They can still get damaged, and they will get knocked back.

As a note, if the mob was already moving to a location when it lose awareness, it will finish going to that location before fully stopping and not moving anymore.

This means you can use unaware mobs to move to defined locations, unlike mobs with no AI.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `bValue` | Sets whether the is aware | ✅ |
| `duration` | Sets the of the value set (ticks) | ❌ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: SET_MOB_AWARE
      Target:
        targetType: SELF
      bValue: false
      duration: 40
```

</div>

Sets the boss to not have awareness for 2 seconds.
</details>

</div>

***

<div align="center">

### SET_ON_FIRE

Sets an entity on fire for the duration.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `duration` | Duration of effect, in ticks | ✅ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: SET_ON_FIRE
      Target:
        targetType: NEARBY_PLAYERS
        range: 10
      duration: 60
```
</div>

Sets a direct target on fire for 1 second.
</details> 

</div>

***

<div align="center">

### SET_TIME

Sets the in-game time of the world the target is in.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `time` | Sets the time | ✅ |


<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: SET_TIME
      Target:
        targetType: SELF
      time: 10000
```

</div>

Sets the time of the world the boss is in to be 0 ticks.
</details>

</div>

***

<div align="center">

### SET_WEATHER

Sets the weather of the world the target is in for a set amount of time.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `weather` | Sets the weather type| ✅ |
| `duration` | Sets the duration of the weather pattern | ✅ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: SET_WEATHER
      Target:
        targetType: SELF
      weather: PRECIPITATION
      duration: 120
```

</div>

Sets the weather of the world the boss is in to be thundering for the next minute.
</details>

</div>

#### weather

The following are valid weather patterns:

- `CLEAR` - Sets the weather to be clear
- `PRECIPITATION` - Sets the weather to rain / snow, depending on the biome, location height and other vanilla Minecraft considerations.
- `THUNDER`- Sets the weather to thunderstorm

***

<div align="center">

### SPAWN_FIREWORKS

Spawns fireworks.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `vValue` | Sets the velocity of the fireworks rocket | ✅ |
| `flicker` | Sets if the firework particles will flicker | ❌ |
| `withTrail` | Sets if the firework rocket will leave a trail | ❌ |
| `power` | Sets the power of the fireworks | ❌ |
| `fireworkEffects` | Sets the effects of the fireworks, relating to how long it will take before exploding | ✅ |
| `fireworkEffectType` | Sets the shape of the firework [from this list ](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/FireworkEffect.Type.html) | ❌ |
| `fireworkEffectTypes` | Sets the shapes of the firework [from this list ](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/FireworkEffect.Type.html). This is a list of shapes - if you want a list of shapes, don't use `fireworkEffectType`! [1] | ❌ |

[1] When using multiple shapes for the fireworks, each shape will use the colors from the list of colors at the same position. Check example below.

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  fireworkShot1:
    Events:
    - EliteMobDamagedEvent
    Actions:
    - action: SPAWN_FIREWORKS
      Target:
        targetType: SELF
        offset: 1,1.5,0
      vValue: .5,-.35,1
      flicker: false
      withTrail: false
      power: 2
      fireworkEffects:
      - [ORANGE, RED]
      - [YELLOW, BLUE]
      fireworkEffectTypes:
      - BALL_LARGE
      - STAR
```

</div>

Spawns fireworks at the boss location offset by x= 1, y= 1.5 and z = 0. Gives the fireworks a velocity of x=.5, y=-.35 and z=1. The fireworks won't flicker nor have trails; power is set to 2, so the fireworks explosion will be delayed by that amount. Finally, there are two lists of color lists: list 1 is orange & red and list 2 is yellow & blue. There are two shapes for the fireworks: BALL_LARGE and STAR. This means that BALL_LARGE (element 1) will use orange & red colors (list 1) and STAR (element 2) will use yellow & blue colors (list 2).
</details>

</div>

#### fireworkEffects

These are the effects the fireworks rocket will show. At least one effect is required. The following are valid effects:

- WHITE, SILVER, GRAY, BLACK, RED, MAROON, YELLOW, OLIVE, LIME, GREEN, AQUA, TEAL, BLUE, NAVY, FUCHSIA, PURPLE, ORANGE


***

<div align="center">

### STRIKE_LIGHTNING

Strikes lightning. This is a visual effect, if you want damage you should add a damage action.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: STRIKE_LIGHTNING
      Target:
        targetType: NEARBY_PLAYERS
        range: 10
```
</div>

Strikes lightning at every player in the same world as the boss.
</details>

</div>

***

<div align="center">

### SPAWN_FALLING_BLOCK

Spawns a falling block at the target. Visual only, does not place the block.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `material` | Sets the material of the falling block. [Check valid types here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) and make sure they are a valid block material. | ✅ |
| `landingScripts` | Sets the list of scripts that will run when the block falls | ✅ |

`landingScripts` works the same way as [`RUN_SCRIPT`](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Actions#run_script) but can accept the special target type `LANDING_LOCATION`.

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: SPAWN_FALLING_BLOCK
      Target:
        targetType: SELF
        offset: 3,10,0
      material: STONE
      landingScripts:
      - LandingScriptExample
  LandingScriptExample:
    Actions:
    - action: PLACE_BLOCK
      Target:
        targetType: LANDING_LOCATION
      material: STONE
```

</div>

On entering combat, this script will spawn a falling stone block 10 blocks above and 3 blocks next to the boss location. Once the block falls, it will run the LandingScriptExample script, which will place a stone block at the location the block landed on.

</details>

***

### SPAWN_PARTICLE

Spawns particles at the target.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `particles` | Lists the particles that will be spawned | ✅ |

#### particles

Particles have their own special settings, which go as follows:

| Values | Details |  Default | Special |
|-|:-:|:-:|:-:|
| `x` | Sets offset of X | 0.01 | (1) |
| `y` | Sets offset of Y | 0.01 | (1) |
| `z` | Sets offset of Z | 0.01 | (1) |
| `amount` | Sets amount of particles spawned | 1 | (1) |
| `speed` | Sets speed of particles | 0.01 | ❌ |
| `particle` | Sets entity type | `FLAME` | [Pick from this list!](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html) |
| `red` | Sets red value | `255` | (2) |
| `green` | Sets green value | `255` | (2) |
| `blue` | Sets blue value | `255` | (2) |
| `toRed` | Sets final red value | `255` | (3) |
| `toGreen` | Sets final green value | `255` | (3) |
| `toBlue` | Sets final blue value | `255` | (3) |

<div align="left">

*(1) If the `amount` is set to 0, `x`, `y` and `z` will set the particle's velocity instead.*

*(2) Only for the `REDSTONE`, `DUST_COLOR_TRANSITION`, `SPELL_MOB` and `SPELL_MOB_AMBIENT` `particle`s*

*(3) Only for the `DUST_COLOR_TRANSITION` `particle`*

</div>

It is important to note that one SPAWN_PARTICLE script can spawn multiple particles. Each particle can then have its own configuration fields within the SPAWN_PARTICLE action. Here is an example:

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Zone:
      shape: CYLINDER
      radius: 4
      borderRadius: 3
      height: 30
      Target:
        targetType: DIRECT_TARGET
      track: true
    Actions:
    - action: SPAWN_PARTICLE
      Target:
        targetType: ZONE_BORDER
      particles:
        - particle: FLAME
          speed: 0.2
        - particle: SMOKE_NORMAL
          speed: 0.1
      amount: 2
      repeatEvery: 10
```

</div>

This will spawn a flame particle and a smoke particle at the boss location.
</details>

</div>

#### Moving a particle:

It is possible to set a specific speed for a particle, and it works the same way the Spigot API does. This allows scripters to set a particle to go in a specific direction at a specific speed. It is not possible to make particles change direction midway. This effect is used in the flamethrower enchantment and boss power.

To move a particle, set `amount: 0`. This will signal to Minecraft that the `x`, `y` and `z` values are actually a vector. This vector sets the direction toward which your particle will go.

Let's say that you want a `FLAME` particle to go up. To do this, you want a positive `y` value, and nothing else. Finally, you will want to set the velocity to what you want the speed to be. Here is a full example:

<div align="center">

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Zone:
      shape: CYLINDER
      radius: 4
      borderRadius: 3
      height: 30
      Target:
        targetType: DIRECT_TARGET
      track: true  
    Actions:
    - action: SPAWN_PARTICLE
      Target:
        targetType: ZONE_BORDER
      particles:
        - particle: FLAME
          amount: 0
          x: 0
          y: 1
          z: 0
          speed: 0.2
        - particle: SMOKE_NORMAL
          speed: 0.1
          amount: 0
          x: 0.5
          y: 1
          z: 0.5
      amount: 3  
      repeatEvery: 10
```

</div>

This will spawn a flame particle at the boss location that will go up.
</details>

</div>

***

<div align="center">

### SUMMON_REINFORCEMENT

Summons reinforcements from EliteMobs Custom Bosses.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `sValue` | Sets the filename of the Custom Boss reinforcement | ✅ |
| `duration` | Sets the duration of the reinforcement (ticks) | ❌ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: SUMMON_REINFORCEMENT
      Target:
        targetType: DIRECT_TARGET
      sValue: your_boss_file.yml
```

</div>

Spawns the reinforcement with the filename "my_boss.yml" at the boss location.
</details>

</div>

***

<div align="center">

### TAG

Adds tags to the boss. Tags are just Strings, or words, that scripters can define. These are only used to run condition checks and have no direct gameplay effect outside of what they are used for in scripts.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `tags` | Sets the tags| ✅ |
| `duration` | Sets the duration of the tags (ticks) | ❌ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobSpawnEvent
    Actions:
    - action: TAG
      Target:
        targetType: SELF
      tags:
      - fireworks
    - action: SPAWN_FIREWORKS
      Target:
        targetType: SELF
      wait: 20  
      offset: 0,3,0
      vValue: 0,.1,0
      flicker: true
      withTrail: true
      power: 1
      fireworkEffects:
      - [ORANGE, RED]
      repeatEvery: 20
      Conditions:
        hasTags:
        - fireworks
```

</div>

Tags the boss with the string "very_sus", which can later be checked through script conditions.
</details>

**Important:** It is only possible to tag player and elite mobs.

</div>

***

<div align="center">

### TELEPORT

Teleports the target(s) to the defined location.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | Sets *who* will get teleported. [General target info here!](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `FinalTarget` | Sets *where* they will be teleported. [General target info here!](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `location` | Teleport location | ✅ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: TELEPORT
      Target: 
        targetType: NEARBY_PLAYERS
        range: 10
      FinalTarget:
        targetType: LOCATION
        location: same_as_boss,0,64,0,0,0
```

</div>

This would teleport all players in the same world as the boss to the coordinates 0, 64, 0 of that world upon its death.

</details>

</div>

#### location

Sets the location where the player will be teleported. The format is the standard EliteMobs `world_name,x,y,z,pitch,yaw`.

<details> 
  <summary>Example</summary>

```yml
location: world,0,64,0,0,0
```
</details>

This has a few special values:
- If the world name is set to `same_as_boss`, it will replace the world name with the name of the world the boss is currently in:

```yml
location: same_as_boss,0,64,0,0,0
``` 
- If there are only three values matching x, y and z the teleport will be done to a location relative to the boss location. If the boss is a regional boss, the location will be relative to the boss' spawn point.


***

<div align="center">

### TITLE_MESSAGE

Sets the action bar message for the targets.

| Values | Details | Mandatory | Special | Default |
|-|:-:|:-:|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ | ❌ | ❌ |
| `title` | Sets the title message | ✅ | Can use color codes with `&` | ❌ |
| `subtitle` | Sets the subtitle message | ✅ | Can use color codes with `&` | ❌ |
| `duration` | Sets the duration of the message (ticks) | ✅ | ❌ | `0` |
| `fadeIn` | Sets fade in time (ticks) | ❌ | ❌ | `0` |
| `fadeOut` | Sets fade out time (ticks) | ❌ | ❌ | `0` |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: TITLE_MESSAGE
      Target: 
        targetType: NEARBY_PLAYERS
        range: 10
      title: "&2Hello World!"
      subtitle: "&2I am a subtitle!"
      duration: 120
      fadeIn: 20
      fadeOut: 20
```

</div>

Will set the action bar to say Hello World to a direct target.
</details>

</div>

***

<div align="center">

### UNTAG

Removes tags from the boss. Check `TAG` to see how tags work.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `tags` | Sets the tags| ✅ |
| `duration` | Sets the duration of the remove of the tags (ticks) | ❌ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobSpawnEvent
    Actions:
    - action: TAG
      Target:
        targetType: SELF
      tags:
      - fireworks
    - action: SPAWN_FIREWORKS
      Target:
        targetType: SELF
      wait: 20  
      offset: 0,3,0
      vValue: 0,.1,0
      flicker: true
      withTrail: true
      power: 1
      fireworkEffects:
      - [ORANGE, RED]
      repeatEvery: 20
      Conditions:
        hasTags:
        - fireworks  
  Example2:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: UNTAG
      Target:
        targetType: SELF
      tags:
      - fireworks
```

</div>

Removes the tag "very_sus" from the boss, which can later be checked through script conditions.
</details>

</div>

***

<div align="center">

### VISUAL_FREEZE

Gives the frozen visual effect to the player & does its associated damage. This should be combined with a repeating script if you don't want the effect to immediately fade.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `Target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `duration` | Duration of effect, in ticks | ✅ |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Events:
    - EliteMobEnterCombatEvent
    Actions:
    - action: VISUAL_FREEZE
      Target:
        targetType: NEARBY_PLAYERS
        range: 10
      duration: 20
      repeatEvery: 20
      times: 5
```

</div>

Gives direct targets the freezing visual for 1 second.
</details> 

</div>

***

# Multiple actions

Sometimes you may want to do several actions all at once when an event happens, like sending multiple messages or doing different actions sequentially. This is easily done! Let's add a potion effect action to our example:

<details> 
<summary><b>Example</b></summary>

```yml
eliteScript:
  MessagePlayers:
    Events:
    - EliteMobDamagedEventByPlayerEvent
    Actions:
    - action: MESSAGE
      Target:
        targetType: ALL_PLAYERS
      message: I am messaging all online players!
    - action: MESSAGE
      Target:
        targetType: DIRECT_TARGET
      message: I am messaging the player that hit the boss!
```
</details>