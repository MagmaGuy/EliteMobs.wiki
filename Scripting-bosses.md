- [EliteMobs Scripting system](#elitemobs-scripting-system)
  * [Adding an EliteScript](#adding-an-elitescript)
    + [Events](#events)
    + [Conditions](#conditions)
    + [Actions](#actions)
      - [Shared attributes](#shared-attributes)
        * [target](#target)
        * [wait](#wait)
        * [range](#range)
      - [Action types](#action-types)
        * [TELEPORT](#teleport)
          + [location](#location)
        * [MESSAGE](#message)
          + [message](#message)
        * [POTION_EFFECT](#potion-effect)
          + [potionEffectType](#potioneffecttype)
          + [amplifier](#amplifier)
          + [duration](#duration)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# EliteMobs Scripting system

The following page covers how to script Custom Bosses. This is an advanced feature and requires some in-depth knowledge of EliteMobs.

## Adding an EliteScript

To start adding an EliteScript to a boss, add the following entry to the boss file:

```yml
eliteScript:
```

**Note: The following is extremely case and space sensitive! Make sure your spaces, line breaks and overall formatting matches the examples!**

Now that you have your script start declared, you can add your specific script. For this example, we're going to create a script called `BasicMessage`:

```yml
eliteScript:
  BasicMessage:
```

EliteScripts have 4 different keys: `Events`, `Conditions`, `Actions` and `Cooldowns`. `Events` and `Actions` are mandatory.

### Events

EliteScripts are event-based. This means that they are launched when a specific event is triggered. The following are the currently valid events:
| Event | Details | Player Target |
|--------------|:-----:|:-----------:|
| EliteMobDamagedByEliteMobEvent | Elite damaged by another elite | ❌ |
| EliteMobDamagedByPlayerEvent | Elite damaged by a player | ✅ |
| EliteMobDamagedEvent | Elite damaged by anything | ❌ |
| EliteMobDeathEvent | Elite death | ❌ |
| EliteMobEnterCombatEvent | Elite enter combat with player | ✅ |
| EliteMobExitCombatEvent | Elite exit combat | ❌ |
| EliteMobHealEvent | Elite full heal | ❌  |
| EliteMobSpawnEvent | Elite spawn | ❌ |
| EliteMobTargetPlayerEvent| Elite target player | ✅ |
| PlayerDamagedByEliteMobEvent| Elite damage player | ✅ |

**Note: "Elite" refers to any aggressive entity spawned by the plugin, no matter if they're a reinforcement, a boss or anything else.**

`Player Target` is used by the Script Action, more on that below.

For our example, we are going to send a message when a boss targets a player or enters combat, so we'll want to use `EliteMobTargetPlayerEvent` and `EliteMobEnterCombatEvent`.

```yml
eliteScript:
  BasicMessage:
    Events:
    - EliteMobTargetPlayerEvent
    - EliteMobEnterCombatEvent
```

### Conditions

Conditions are currently unimplemented. Coming soon!

### Actions

Actions are at the core of the script. These determine what the script does and allows you to set custom intervals.

Actions always start with the type of action you are going to do. Different action types serve different functions. Additionally, all actions have a target or targets. Actions can also have a wait timer, to make sure that they things happen at customizable delays. Finally, actions can also have several other fields specific to the action type.


#### Shared attributes

##### target

The `target` value sets what is being targeted in the event. This is used by all actions. The value values are as follow:

- `NEARBY_PLAYERS` - targets players in radius defined by `range`, default is 20.
- `WORLD_PLAYERS` - targets all players in the same world
- `ALL_PLAYERS` - targets all online players
- `PLAYER` - targets the player in the action's event, requires an event with a player target
- `SELF` - targets the boss in the event

##### wait

The `wait` values sets the amount of time to wait before running the action. Please note that actions will not wait for the previous action to complete before firing, meaning that if you want to send one message 1 second after the event and another message 2 seconds after the event you will have to set two different wait timers, one for 1 second and the other for 2 seconds.

Wait is set in ticks, where 20 ticks should be 1 second assuming the server is running at 20 TPS.

##### range

The `range` value sets the range of the action. This does different things for different actions. The distance is set in blocks, and the default is 20.0 blocks.

#### Action types

##### TELEPORT

Teleports the target(s) to the defined location.

Requirements:
- `target`
- `location`

###### location

Sets the location where the player will be teleported. The format is the standard EliteMobs `world_name,x,y,z,pitch,yaw`. Example:

```yml
location: world,0,64,0,0,0
```

This has a few special values:
- If the world name is set to `same_as_boss`, it will replace the world name with the name of the world the boss is currently in:
```yml
location: same_as_boss,0,64,0,0,0
``` 
- If there are only three values matching x, y and z the teleport will be done to a location relative to the boss location. If the boss is a regional boss, the location will be relative to the boss' spawn point. *still in development

```yml
location: 10,0,10
```

##### MESSAGE

Sends a message to the target(s).

Requirements:
- `target`
- `message`

###### message

Sets the message that will be sent in this action. Example:

```yml
message: "Hello!"
```

##### POTION_EFFECT

Applies a specific potion effect to the target(s).

Requirements:
- `target`
- `potionEffectType`
- `amplifier`
- `duration`

###### potionEffectType

Sets the type of potion effect that will be applied. Uses the minecraft namespaced keys for the potion effects. Example:

```yml
potionEffectType: slowness
```

###### amplifier

Sets the amplifier (or level) of the potion effect. As a reminder, potion effects start at level 0, not 1. An amplifier of 1 is level 2. Example:

```yml
amplifier: 0
```

###### duration

Sets the duration of the potion effect, in ticks. Example:

```yml
duration: 20
```