- [Adding an EliteScript](#adding-an-elitescript)
  * [Events](#events)
  * [Conditions](#conditions)
  * [Actions](#actions)
    + [Shared attributes](#shared-attributes)
    + [Action types](#action-types)
      - [TELEPORT](#teleport)
      - [MESSAGE](#message)
      - [POTION_EFFECT](#potion-effect)
      - [EFFECT_ZONE](#effect-zone)
      - [DAMAGE](#damage)
      - [RUN_SCRIPT](#run-script)
  * [Cooldowns](#cooldowns)
  * [Multiple actions](#multiple-actions)
- [Adding multiple EliteScripts](#adding-multiple-elitescripts)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


EliteMobs Scripting system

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

EliteScripts have 4 different keys: `Events`, `Conditions`, `Actions` and `Cooldowns`. Only `Actions` are mandatory.

### Events

EliteScripts are event-based. This means that they are launched when a specific event is triggered. The following are the currently valid events:
| Event | Details | Direct Target |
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
| ElitePhaseSwitchEvent | Boss spawn from phase switch | ❌ |

**Note: "Elite" refers to any aggressive entity spawned by the plugin, no matter if they're a reinforcement, a boss or anything else.**

`Direct Target` is used by the Script Action, more on that below.

For our example, we are going to send a message when a boss targets a player or enters combat, so we'll want to use `EliteMobTargetPlayerEvent` and `EliteMobEnterCombatEvent`.

```yml
eliteScript:
  BasicMessage:
    Events:
    - EliteMobTargetPlayerEvent
    - EliteMobEnterCombatEvent
```

### Conditions

Conditions limit whether the script will run after getting called by the event. Conditions are special because they can also be inserted anywhere in the actions directly, meaning that you can have one set of conditions for the whole script but also individual conditions for specific actions.

#### bossIsAlive

Sets the condition to be whether the boss is alive.

<details> 
  <summary>Example</summary>
  
  ```yml
  bossIsAlive: false
  ```
  Will only run if the boss is dead.
  </details>

### Actions

Actions are at the core of the script. These determine what the script does and allows you to set custom intervals.

Actions always start with the type of action you are going to do. Different action types serve different functions. Additionally, all actions have a target or targets. Actions can also have a wait timer, to make sure that they things happen at customizable delays. Finally, actions can also have several other fields specific to the action type.


#### Shared attributes

##### target

The `target` value sets what is being targeted in the event. This is used by all actions. The value values are as follow:

- `NEARBY_PLAYERS` - targets players in radius defined by `range`, default is 20.
- `WORLD_PLAYERS` - targets all players in the same world
- `ALL_PLAYERS` - targets all online players
- `DIRECT_TARGET` - targets the entity in the action's event. In the specific case of the `behavior` field of `EFFECT_ZONE`, targets entities inside the zone, more on that below.
- `SELF` - targets the boss

##### wait

The `wait` values sets the amount of time to wait before running the action. Please note that actions will not wait for the previous action to complete before firing, meaning that if you want to send one message 1 second after the event and another message 2 seconds after the event you will have to set two different wait timers, one for 1 second and the other for 2 seconds.

Wait is set in ticks, where 20 ticks should be 1 second assuming the server is running at 20 TPS.

<details> 
  <summary>Example</summary>
  
  ``yml
  wait: 20
  ```
  </details>

##### range

The `range` value sets the range of the action. This does different things for different actions. The distance is set in blocks, and the default is 20.0 blocks.

<details> 
  <summary>Example</summary>
  
  ```yml
  range: 20.0
  ```
  </details>

##### repeatEvery

The `repeatEvery` value sets the interval, in ticks, at which the action will run, creating a repeating action. 

<details> 
  <summary>Example</summary>

```yml
repeatEvery: 20
```
</details>

Will make an action repeat every second.

##### times

The `times` value sets the amount of times a repeating task will run. 

<details> 
  <summary>Example</summary>

```yml
times: 10
```
</details>

Will make a repeating action run 10 times. Requires the `repeatEvery` value to be configured.

##### scripts

The `script` values make the action run another script in the boss configuration file.
<details> 
  <summary>Example</summary>
  
```yml
script:
- MyCoolScript
```
</details>

Will run a script called `MyCoolScript`, assuming that one exists in the boss file.

#### Action types

##### TELEPORT

Teleports the target(s) to the defined location.

Requirements:
- `target`
- `location`

###### location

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
- If there are only three values matching x, y and z the teleport will be done to a location relative to the boss location. If the boss is a regional boss, the location will be relative to the boss' spawn point. *still in development

<details> 
  <summary>Example</summary>
  
```yml
location: 10,0,10
```
</details>

###### Example

Example teleport:

<details> 
  <summary>Example</summary>

```yml
- action: TELEPORT
  target: WORLD_PLAYERS
  location: same_as_boss,0,64,0,0,0
```
</details>

This would teleport all players in the same world as the boss to the coordinates 0, 64, 0 of that world.

##### MESSAGE

Sends a message to the target(s).

Requirements:
- `target`
- `message`

###### message

Sets the message that will be sent in this action. Example:
<details> 
  <summary>Example</summary>
  
```yml
message: "Hello!"
```
</details>

*Note: color codes can be used!*

###### Example

Example message:
<details> 
  <summary>Example</summary>
  
```yml
- action: MESSAGE
  target: ALL_PLAYERS
  message: "&2Hello World!"
```
</details>

##### POTION_EFFECT

Applies a specific potion effect to the target(s).

Requirements:
- `target`
- `potionEffectType`
- `amplifier`
- `duration`

###### potionEffectType

Sets the type of potion effect that will be applied. Uses the minecraft namespaced keys for the potion effects. 

<details> 
  <summary>Example</summary>
  
```yml
potionEffectType: slowness
```
</details>

###### amplifier

Sets the amplifier (or level) of the potion effect. As a reminder, potion effects start at level 0, not 1. An amplifier of 1 is level 2.

<details> 
  <summary>Example</summary>
  
```yml
amplifier: 0
```
</details>

###### duration

Sets the duration of the potion effect, in ticks.

<details> 
  <summary>Example</summary>
  
```yml
duration: 20
```
</details>

###### Potion Effect Example

Example potion effect:

<details> 
  <summary>Example</summary>

```yml
- action: POTION_EFFECT
  target: DIRECT_TARGET
  potionEffectType: slowness
  amplifier: 0
  duration: 20
```
</details>

This adds a level 1 slowness potion effect to a direct entity for 1 second (20 ticks).


##### EFFECT_ZONE

This is one of the most complex action types in the plugin, and also the one which allows the most creative freedom.

Effect zones allow you to define a geometric shape within which an action can occur. Any action can be configured to happen while inside of the zone, from damaging a player, to sending them a message, to applying potion effects, to teleporting them elsewhere.

Requirements:
- `target` - In the case of `EFFECT_ZONE`, **target defines where the zone will appear**.
- `shape`
- `radius`
- `height`

*Note: Radius and height are currently mandatory because only cylinders can be defined. Actual required fields will depend on the desired shape.*

###### shape

Sets the shape of the zone. Currently only `CYLINDER` is valid.

<details> 
  <summary>Example</summary>
```yml
shape: CYLINDER
```
</details>

###### radius

Sets the radius of the zone. 

<details> 
  <summary>Example</summary>
  
```yml
radius: 5.0
```
</details>

###### height

Sets the height of the zone.

<details> 
  <summary>Example</summary>
  
```yml
height: 3.0
```
</details>

###### behavior

Sets the scripts to run for players inside of the shape. This is where the magic happens.
<details> 
  <summary>Example</summary>
  
```yml
behavior: NextScript
```

Will run the script NextScript if such a script is defined inside of the boss file.
</details>

**Important!** This sets the `DIRECT_TARGET` to be the entity in the zone! Use `DIRECT_TARGET` in scripts linked through behavior to target the entity correctly!

###### filter

Sets the entity type to filter in the zone. Valid values:

- `PLAYER` - Only targets players in the zone
- `ELITE` - Only targets elites in the zone
- `LIVING` - Targets all living entities in the zone

<details> 
  <summary>Example</summary>
  
  ```yml
  filter: PLAYER
  ```
  Will only include players as `DIRECT_TARGET` for the `behavior` scripts.
  </details>
  
  
###### track

Sets whether the region will follow the target or stick to the location it first landed on.

<details> 
  <summary>Example</summary>
  
  ```yml
  track: false
  ```
  </details>
  
  
<details> 
  <summary>Advanced configuration hints</summary>
  

Imagine that you want a zone that initially tracks players around, then stops for a couple of seconds, then does damage. You may think it is impossible, but all you need to do is understand how to script it.

Here is how I would recommend doing it:

1) Create your first script. Create an `EFFECT_ZONE` action set to track the target of `NEARBY_PLAYERS` with whatever range you want. Make sure the `EFFECT_ZONE` has the warning particles you want and that it repeats as often as you feel is adequate by using `repeatEvery`and `times`. Make sure it triggers when you want it to trigger, and that it has the cooldown values you want.
2) Create a `RUN_SCRIPT` action. Set the `wait` value to be equal to the duration of your warning `EFFECT_ZONE` from the first step. At the end of that script call the script in the next step.
3) Create your second script. Create another `EFFECT_ZONE`. Do not give it any triggers - you will be calling this one with the `RUN_SCRIPT` from step 2. Give it some warning particles, possibly the same from step 1, and make sure once again that it repeats for as many times as you feel to be adquate. Now, make sure that it does not track.
4) Add another action to your second script. It's going to be another `EFFECT_ZONE`. Make sure you wait for as long as the action in step 3 takes to do, and then start yet another repeating task. This time, make the particles different to show that they are going to be doing damage.
5) Add one last action to your second script. It's your last `EFFECT_ZONE`. Do the same as in step 4, but make sure that the intervals fit with dealing damage. Particles usually run more frequently than damage ticks as spamming damage is rarely a good idea and particles have a very short duration. On the behavior of this `EFFECT_ZONE`, call the script on step 6.
6) Finally, create your third script. Just put one `DAMAGE` action on there. Set your multiplier and you're done! An advanced power that initially tracks players, then stops for a short while before doing damage for a period of time.

Obviously, this can be used for far more creative things as well.
</details>

###### particles

Sets the particles to spawn in the `EFFECT_ZONE` to indicate its existance. This is a special format since particles can have several options, and in the future will be used for other action types as well. Example:

It has the following sub-fields:
- `x` Sets the x offset of the particle
- `y` Sets the y offset of the particle
- `z` Sets the z offset of the particle
- `amount` Sets the amount of particles per block of the shape
- `speed` Sets the speed of the particle
- `particle` Sets the particle type, as defined in the Spigot API

<details> 
  <summary>Example</summary>
  
```yaml
particles:
  x: 0.1
  y: 0.1
  z: 0.1
  particle: FLAME
  speed: 0.01
  amount: 1
```
</details>

###### Example

Example of a zone:

<details> 
  <summary>Example</summary>
  
```yml
- action: EFFECT_ZONE
  shape: CYLINDER
  radius: 5.0
  height: 3.0
  particles:
    x: 0.1
    y: 0.1
    z: 0.1
    particle: SOUL
    amount: 1
  behavior:
  - NextScript
```
</details>

##### DAMAGE

This is how you can damage entities as other entities.

*Note: this natively uses the EliteMobs damage system! This means that you will see the normal elite armor reduction from strikes. More on this in the multipliers section.*

Requirements:
- `target`
- `multiplier`

###### multiplier

Sets the damage multiplier of the boss for the effect.

**Important** in order to make powers scale easily and automatically, damage is applied by having the boss hit the player once and multiplying the base damage of the boss with the multiplier.

This means that a multiplier of 1.0 is the same as a normal hit from the boss. 2.0 is a hit 2x the normal strength, and 0.5 is 50% as hard.

<details> 
  <summary>Example</summary>
  
  ```yml
  multiplier: 2.0
  ```
  Sets the damage to be twice the amount of base damage the boss would deal to the player.
  </details>

##### RUN_SCRIPT

This simply runs the scripts defined in `scripts`. Any action can do this, this action only exists as a convenience tool for when you just want to do that.

<details> 
  <summary>Advanced configuration hint</summary>
  
  Part of the mechanics for the Frost Palace include a power where the Frost Queen starts setting down frost zones which players can't enter without getting damaged and debuffed.
  At the core of this power is a `RUN_SCRIPT` action, which calls the script which creates the `EFFECT_ZONE` which handles the warning and debuff phases.
  This way, instead of creating and chaining several `EFFECT_ZONE` actions in order to get the power to work, the same thing can be achieved with just 3 scripts and comparatively next to no scripting. 
  </details>

##### SET_ON_FIRE

Sets a player on fire for the duration.

##### VISUAL_FREEZE

Gives the frozen visual effect to the player & does its associated damage. This should be combined with a repeating script if you don't want the effect to immediately fade.

##### PLACE_BLOCK

Places a block at the target location(s).

##### RUN_COMMAND_AS_PLAYER

Runs a command as a player. Requires the target to be players.

##### RUN_COMMAND_AS_CONSOLE

Runs a command as console.

###### Full Example

Following with the earlier example of sending players a message, we can now add the action:

<details> 
  <summary>Example</summary>

```yml
eliteScript:
  BasicMessage:
    Events:
    - EliteMobTargetPlayerEvent
    - EliteMobEnterCombatEvent
    Actions:
    - action: MESSAGE
      target: DIRECT_TARGET
      message: "I see you!"
```
</details>

### Cooldowns

Cooldowns set the amount of time that must pass before the boss is eligible to do a both the same script or any other power*.

* note: some powers are not currently affected by cooldowns.

Cooldowns have two values:

#### local_cooldown

`local_cooldown` sets the time, in ticks, before the same script can happen again. Example:

<details> 
  <summary>Example</summary>

```yml
local_cooldown: 60
```
</details>

#### global_cooldown

`global_cooldown` sets the time, in ticks, before any other script or power can happen again[1]. Example:

<details> 
  <summary>Example</summary>
  
```yml
global_cooldown: 20
```
</details>

[1] some of the older powers are currently unaffected by this, it is a work in progress.

#### Example

Finally, let's make our previous message example only trigger every 3 seconds, and stop other powers from firing for 1 second:

<details> 
  <summary>Example</summary>

```yml
eliteScript:
  BasicMessage:
    Events:
    - EliteMobTargetPlayerEvent
    - EliteMobEnterCombatEvent
    Actions:
    - action: MESSAGE
      target: DIRECT_TARGET
      message: "I see you!"
    Cooldowns:
    - local_cooldown: 60
    - global_cooldown: 20
```
</details>

And that's all you need to create an Elite Script! But what if you want multiple actions?

### Multiple actions

Sometimes you may want to do several actions all at once when an event happens, like sending multiple messages or doing different actions sequentially. This is easily done! Let's add a potion effect action to our example:

<details> 
  <summary>Example</summary>

```yml
eliteScript:
  BasicMessage:
    Events:
    - EliteMobTargetPlayerEvent
    - EliteMobEnterCombatEvent
    Actions:
    - action: MESSAGE
      target: DIRECT_TARGET
      message: "I see you!"
    - action: POTION_EFFECT
      target: NEARBY_PLAYERS
      range: 40
      potionEffectType: slowness
      amplifier: 0
      duration: 120
    Cooldowns:
    - local_cooldown: 60
    - global_cooldown: 20
```
</details>

## Adding multiple EliteScripts

You can have multiple actions on an event, but what if you want multiple scripts on the same boss? This is as simple as creating a new script entry! Let's expand the previous example with a teleport.

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  BasicMessage:
    Events:
    - EliteMobTargetPlayerEvent
    - EliteMobEnterCombatEvent
    Actions:
    - action: MESSAGE
      target: DIRECT_TARGET
      message: "I see you!"
    - action: POTION_EFFECT
      target: DIRECT_TARGET
      range: 40
      potionEffectType: slowness
      amplifier: 0
      duration: 120
    Cooldowns:
    - local_cooldown: 60
    - global_cooldown: 20
  BasicTeleport:
    Events:
    - EliteMobSpawnEvent
    Actions:
    - action: TELEPORT
      target: ALL_PLAYERS
      location: same_as_boss,-32,64,32,0,0
    Cooldowns:
    - local_cooldown: 60
    - global_cooldown: 20
```
</details>
The boss now has two scripts that work independently: BasicMessage and BasicTeleport!