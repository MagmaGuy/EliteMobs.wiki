# Targets

Targets are a central part of Elite Scripts, and are required for Actions and Zones to work.

The following are all the valid targets:

| Target Type | Details | Special |
|--------------|:-----------:|:-----------:|
| `NEARBY_PLAYERS` | Players in range | Requires `range`
| `WORLD_PLAYERS` | Players in world | ❌
| `ALL_PLAYERS` | Players in the server | ❌
| `DIRECT_TARGET` | Players in event | [Requires compatible event](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Events)
| `SELF` | Elite using power | ❌
| `LOCATION` | Specific location | Requires `location`
| `LOCATIONS` | Several specific locations | Requires `locations`
| `ZONE_FULL` | Targets inside of zone | [Requires `Zone`](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Zones)
| `ZONE_BORDER` | Targets border of zone | [Requires `Zone`](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Zones)

## range

Sets the range for nearby players. Format: `range: 20.0`. Default is 20.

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
      target: SELF
      radius: 4.0
      shape: CYLINDER
      height: 1
      filter: PLAYER
      borderRadius: 3.0
    Actions:
    - action: SPAWN_PARTICLE
      target: ZONE_BORDER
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