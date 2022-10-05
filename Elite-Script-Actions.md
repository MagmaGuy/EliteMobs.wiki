# Actions

Actions are at the core of the script. These determine what the script does and allows you to set custom intervals.

Actions always start with the type of action you are going to do. Different action types serve different functions. Additionally, all actions have a target or targets. Actions can also have a wait timer, to make sure that they things happen at customizable delays. Finally, actions can also have several other fields specific to the action type.


## Shared attributes

### target

[**Read about targets here!**](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets)

**Note:** Only one target field can be defined per action!

### wait

The `wait` values sets the amount of time to wait before running the action. Please note that actions will not wait for the previous action to complete before firing, meaning that if you want to send one message 1 second after the event and another message 2 seconds after the event you will have to set two different wait timers, one for 1 second and the other for 2 seconds.

Wait is set in ticks, where 20 ticks should be 1 second assuming the server is running at 20 TPS.

<details> 
  <summary>Example</summary>
  
  ```yml
  wait: 20
  ```
</details>

### range

The `range` value sets the range of the action. This does different things for different actions. The distance is set in blocks, and the default is 20.0 blocks.

<details> 
  <summary>Example</summary>
  
```yml
range: 20.0
```
</details>

### repeatEvery

The `repeatEvery` value sets the interval, in ticks, at which the action will run, creating a repeating action. 

<details> 
  <summary>Example</summary>

```yml
repeatEvery: 20
```
</details>

Will make an action repeat every second.

**Note: Combine this with `times` to make this a finite task!**

### times

The `times` value sets the amount of times a repeating task will run. 

<details> 
  <summary>Example</summary>

```yml
times: 10
```
</details>

Will make a repeating action run 10 times. Requires the `repeatEvery` value to be configured.

### scripts

The `scripts` values make the action run another script in the boss configuration file.
<details> 
  <summary>Example</summary>
  
```yml
script:
- MyCoolScript
```
</details>

Will run a script called `MyCoolScript`, assuming that one exists in the boss file.

## Action types

### TELEPORT

Teleports the target(s) to the defined location.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `location` | Teleport location | ✅ |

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

<details> 
  <summary>Example</summary>

```yml
eliteScript:
  Events:
  - EliteMobDeathEvent
  Example:
    Actions
    - action: TELEPORT
      target: WORLD_PLAYERS
      location: same_as_boss,0,64,0,0,0
```
</details>

This would teleport all players in the same world as the boss to the coordinates 0, 64, 0 of that world upon its death.

### MESSAGE

Sends a message to the target(s).

| Values | Details | Mandatory | Special |
|-|:-:|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ | ❌ |
| `sValue` | Message | ✅ | Can use color codes with `&` |

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Actions:
      - action: MESSAGE
      target: ALL_PLAYERS
      sValue: "&2Hello World!"
```

Will send a message to all online players.
</details>

### BOSS_BAR_MESSAGE

Adds a bossbar to the target(s).

| Values | Details | Mandatory | Special |
|-|:-:|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ | ❌ |
| `sValue` | Message | ✅ | Can use color codes with `&` |
| `duration` | Duration of the boss bar in ticks | ✅ | ❌ |

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Actions:
      - action: BOSS_BAR_MESSAGE
      target: DIRECT_TARGET
      duration: 20
      sValue: "&2Hello World!"
```

Will set a boss bar saying Hello World to a direct target for 1 second.
</details>

### ACTION_BAR_MESSAGE

Sets the action bar message for the targets.

| Values | Details | Mandatory | Special |
|-|:-:|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ | ❌ |
| `sValue` | Message | ✅ | Can use color codes with `&` |

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Actions:
      - action: ACTION_BAR_MESSAGE
      target: DIRECT_TARGET
      sValue: "&2Hello World!"
```

Will set the action bar to say Hello World to a direct target.
</details>

### TITLE_MESSAGE

Sets the action bar message for the targets.

| Values | Details | Mandatory | Special | Default |
|-|:-:|:-:|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ | ❌ | ❌ |
| `title` | Sets the title message | ✅ | Can use color codes with `&` | ❌ |
| `subtitle` | Sets the subtitle message | ✅ | Can use color codes with `&` | ❌ |
| `duration` | Sets the duration of the message (ticks) | ✅ | ❌ | `0` |
| `fadeIn` | Sets fade in time (ticks) | ❌ | ❌ | `0` |
| `fadeOut` | Sets fade out time (ticks) | ❌ | ❌ | `0` |

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Actions:
      - action: ACTION_BAR_MESSAGE
      target: DIRECT_TARGET
      sValue: "&2Hello World!"
```

Will set the action bar to say Hello World to a direct target.
</details>

### POTION_EFFECT

Applies a specific potion effect to the target(s).

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `potionEffectType` | Effect type, [valid list is here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html) | ✅ |
| `amplifier` | Potion effect level (starts at 0) | ✅ |
| `duration` | Duration of the effect (ticks) | ✅ |

<details> 
  <summary>Example</summary>

```yml
eliteScript:
  Example:
  - action: POTION_EFFECT
    target: DIRECT_TARGET
    potionEffectType: slowness
    amplifier: 0
    duration: 20
```
This adds a level 1 slowness potion effect to a direct entity for 1 second (20 ticks).
</details>


### DAMAGE

This is how you can damage entities as other entities.

*Note: this natively uses the EliteMobs damage system! This means that you will see the normal elite armor reduction from strikes. More on this in the multipliers section.*

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `multiplier` | Damage multiplier | ✅ |


#### multiplier

Sets the damage multiplier of the boss for the effect.

**Important** in order to make powers scale easily and automatically, damage is applied by having the boss hit the player once and multiplying the base damage of the boss with the multiplier.

This means that a multiplier of 1.0 is the same as a normal hit from the boss. 2.0 is a hit 2x the normal strength, and 0.5 is 50% as hard.

<details> 
  <summary>Example</summary>
  
  ```yml
eliteScript:
  Example:
    Actions:
    - action: DAMAGE
      target: DIRECT_TARGET
      multiplier: 0.5
  ```
  Sets the damage to be half the amount of base damage the boss would deal to the player, taking damage reductions into account.
</details>

### RUN_SCRIPT

This simply runs the scripts defined in `scripts`. Any action can do this, this action only exists as a convenience action for when you just want to do that.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `scripts` | Scripts that will be run | ✅ |

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  ScriptRunner:
    Events:
    - EliteMobDamagedByPlayerEvent
    Actions:
    - action: RUN_SCRIPT
      scripts:
      - Example1
      - Example2
  Example1:
    Actions:
    - action: DAMAGE
      target: DIRECT_TARGET
      multiplier: 0.5
  Example2:
    Actions:
    - action: MESSAGE
      target: DIRECT_TARGET
      multiplier: "&2Gotcha back!"
```
When an elite gets damaged, runs ScriptRunner, which runs Example1 and Example2.
</details>

### SET_ON_FIRE

Sets a player on fire for the duration.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `duration` | Duration of effect, in ticks | ✅ |

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Actions:
    - action: SET_ON_FIRE
      target: DIRECT_TARGET
      duration: 20
```
Sets a direct target on fire for 1 second.
</details> 

### VISUAL_FREEZE

Gives the frozen visual effect to the player & does its associated damage. This should be combined with a repeating script if you don't want the effect to immediately fade.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `duration` | Duration of effect, in ticks | ✅ |

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Actions:
    - action: VISUAL_FREEZE
      target: DIRECT_TARGET
      duration: 20
```
Gives direct targets the freezing visual for 1 second.
</details> 

### PLACE_BLOCK

Places a block at the target location(s) for the duration.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `material` | Material of the block, [full list here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) | ✅ |
| `duration` | Duration of effect, in ticks | ❌ |

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Actions:
    - action: PLACE_BLOCK
      target: DIRECT_TARGET
      duration: 20
      material: LAVA
```
Places lava down at the Direct Target's location for 1 second.
</details>

*Note: If no duration is defined, the block placement is permanent.*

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
  <summary>Example</summary>
  
  ```yml
  - action: RUN_COMMAND_AS_PLAYER
    target: DIRECT_TARGET
	command: say Hello world!
  ```
  Makes the player run the say command with Hello world!, meaning they just say "Hello world!"
</details> 

### RUN_COMMAND_AS_CONSOLE

Runs a command as console.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `sValue` | Command that will be run | ✅ |

**Note: there are placeholders available! Check RUN_COMMAND_AS_PLAYER, they're the same**

<details> 
  <summary>Example</summary>
  
  ```yml
  - action: RUN_COMMAND_AS_CONSOLE
    target: DIRECT_TARGET
    command: broadcast Hello world!
```
Makes console broadcast the message "Hello world!"
</details> 

### STRIKE_LIGHTNING

Strikes lightning. This is a visual effect, if you want damage you should add a damage action.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |

### SPAWN_PARTICLE

Spawns particles at the target.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |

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

*(1) If the `amount` is set to 0, `x`, `y` and `z` will set the particle's velocity instead.*

*(2) Only for the `REDSTONE`, `DUST_COLOR_TRANSITION`, `SPELL_MOB` and `SPELL_MOB_AMBIENT` `particle`s*

*(3) Only for the `DUST_COLOR_TRANSITION` `particle`*

### SET_MOB_AI

Sets if the mob has AI. In Minecraft, mobs with no AI will not move and will not attack. They can still get damaged, but damaging them will not result in them getting knocked back.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `bValue` | Sets whether the boss has AI | ✅ |
| `duration` | Sets the of the value set (ticks) | ❌ |

### SET_MOB_AWARE

Sets if the mob is aware. In Minecraft, mobs that are not aware will not move to new locations and will not attack. They can still get damaged, and they will get knocked back.

As a note, if the mob was already moving to a location when it lose awareness, it will finish going to that location before fully stopping and not moving anymore.

This means you can use unaware mobs to move to defined locations, unlike mobs with no AI.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `bValue` | Sets whether the is aware | ✅ |
| `duration` | Sets the of the value set (ticks) | ❌ |

### PLAY_SOUND

Plays an in-game sound.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `sValue` | Sets the name of the sound to be played | ✅ |

### PUSH

Pushes a target by a set vector.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `vVector` | Sets vector of the velocity that will be applied | ✅ |

### SUMMON_REINFORCEMENT

Summons reinforcements from EliteMobs Custom Bosses.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `sValue` | Sets the filename of the Custom Boss reinforcement | ✅ |
| `duration` | Sets the duration of the reinforcement (ticks) | ❌ |

### SPAWN_FIREWORKS

Spawns fireworks.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |

### MAKE_INVULNERABLE

Makes a target invulnerable.

| Values | Details | Mandatory |
|-|:-:|:-:|
| `target` | [More info here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) | ✅ |
| `invulnerable` | Sets if the boss is invulnerable | ✅ |
| `duration` | Sets the duration of the invulnerability (ticks) | ❌ |

# Multiple actions

Sometimes you may want to do several actions all at once when an event happens, like sending multiple messages or doing different actions sequentially. This is easily done! Let's add a potion effect action to our example:

<details> 
  <summary>Example</summary>

```yml
eliteScript:
  MessagePlayers:
    Events:
    - EliteMobDamagedEventByPlayerEvent
    Actions:
    - action: MESSAGE
      target: ALL_PLAYERS
      message: I am messaging all online players!
    - action: MESSAGE
      target: DIRECT_TARGET
	  message: I am messaging the player that hit the boss!
```
</details>