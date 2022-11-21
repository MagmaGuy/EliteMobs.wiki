# Targets

Targets are a central part of Elite Scripts, and are required for Actions and Zones to work.

The following are all the valid targets:

<div align="center">

| Target Type | Details | Special |
|--------------|:-----------:|:-----------:|
| `NEARBY_PLAYERS` | Players in range | Requires [`range`](#range) |
| `WORLD_PLAYERS` | Players in world | ❌ |
| `ALL_PLAYERS` | Players in the server | ❌ |
| `DIRECT_TARGET` | Players in event | [Requires compatible event](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Events) |
| `SELF` | Elite using power | ❌ |
| `SELF_SPAWN` | Targets the spawn location of a boss| ❌ |
| `LOCATION` | Specific location | Requires [`location`](#location) |
| `LOCATIONS` | Several specific locations | Requires [`locations`](#locations) |
| `ZONE_FULL` | Targets inside of zone | [Requires `Zone`](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Zones) |
| `ZONE_BORDER` | Targets border of zone | [Requires `Zone`](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Zones) |

</div>

**Important note: Offsets**

If your action requires a location and not an entity, then you can offset the target location by a vector.

Only actions that apply to entities require entities. SET_MOB_AI, POTION_EFFECT and RUN_COMMAND_AS_PLAYER would require entities, and can therefore not be offset.

However, actions like STRIKE_LIGHTNING and PLACE_BLOCK don't require entity targets, meaning these can be offset.

Offsetting means that you can change the position of where you want your action to run. As an example, if you want to cage a player, you will want to target the player's location, and then offset that location a bunch of times so you have all the blocks you need around the player.

Offsets use the following format: `offset: x,y,z`. As an example, if you want to get the block under a player, you can do `offset: 0,-1,0`.

## range

Sets the range for nearby players. Format: `range: 20.0`. Default is 20.

## DIRECT_TARGET

Some events have a direct target. This means an entity other than the boss that caused the event to happen (usually a player). As an example, the `EliteMobDamagedByPlayerEvent` event has the player hitting the elite as the `DIRECT_TARGET`. More on that [here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Events).

## location

Sets a specific location. Format: `location: worldname,x,y,z,pitch,yaw`.

## locations

Same as `location` but for a list of locations. Format:

```yml
locations:
- worldname,x,y,z,pitch,yaw
- worldname,x,y,z,pitch,yaw
```

## Targeting zones

Zones are the most complex the system gets, because they require two targets.

The first target, which goes in the `Zone` part of the script, targets where the zone will show up. Setting it to `SELF` will make the zone appear on the boss, setting it to `NEARBY_PLAYERS` will set it to appear on the nearby players. One zone effect can have multiple shapes - this basically just means that if your zone is a `SPHERE` and you have several targets set, you will get several spheres.

The second target, which goes into the `Actions`, sets where the action will happen. If you want an action to happen in a zone, you have two options: `ZONE_FULL` and `ZONE_BORDER`. The first option uses the whole area, whereas the second option only uses the edges of the shapes.

Let's create look at an example:

```yml
eliteScript:
  Example:
    Events:
    - EliteMobDamagedEvent
    Cooldowns:
      local: 1200
      global: 1200
    Zone:
      Target:
        targetType: SELF
      radius: 4.0
      shape: CYLINDER
      height: 1
      filter: PLAYER
      borderRadius: 3.0
    Actions:
    - action: SPAWN_PARTICLE
      Target:
        targetType: ZONE_BORDER
      times: 48
      repeatevery: 10
      particles:
      - particle: FIREWORKS_SPARK
        amount: 5
        x: 0.4
        y: 0.4
        z: 0.4
```

In this example, when a boss gets hit, a cooldown starts which lasts 1200 ticks (1 minute assuming 20TPS). The script creates a cylindrical zone with a radius of 4 blocks and a height of 1 block. Since the target of the area is `SELF`, the power will happen on the boss.

There is only one action in this example, which spawns a particle. The target of the action is `ZONE_BORDER`, which means it will spawn the FIREWORKS_SPARK particle several times at the edge of the cylinder. In this case, this will essentially draw a circle of particles around the boss.

## track

Sets if a target (usually a zone) should be updated as it runs, assuming it runs over a period of time. Format: `track: true`. Defaults to true.

To best explain this one, let's come up with two examples.

### Example 1

Let's say you want to make a power where players have to dodge a boss. To do this, you decide to create a sphere around the boss that will damage players if they approach the boss. For the duration of the effect, the particles will tell the players that they should be running away from the boss.

In this case, you will want to set `track` to `true`, as you want the zone to keep following the boss.

***Note: the track setting goes on every single individual Script Action!***

### Example 2

Let's say that you want to make a power where the boss leaves particles on the floor where players are standing, and they have to dodge before they start dealing damage. To do this, you make the target of the zone `NEARBY_PLAYERS` and set some particles to warn players that it is about to happen. After a few seconds, the zones do damage.

By default, even as players try to run away, the zones will follow them. This is probably not great. To solve this, set `track` to `false`. By doing this, you guarantee that the zone will not move from where it was originally placed.

**Note:** *If you have a script with two phases - a warning phase and a damage phase - keep in mind that locations get picked at the start of the wait time, otherwise this would not work. This means that if you want zones not to track, you should not be using the `RUN_SCRIPT` action to wait the set amount of time and call another script at the moment of damage, since the zone would be generated at the end of the wait time. Advanced users can use this for even more advanced mechanics!*