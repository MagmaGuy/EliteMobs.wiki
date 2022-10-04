# Targets

Targets are a central part of Elite Scripts, and are required for Actions and Zones to work.

The following are all the valid targets:

| Target Type | Details | Special |
|--------------|:-----------:|:-----------:|
| `NEARBY_PLAYERS` | Players in range | Requires `range`
| `WORLD_PLAYERS` | Players in world | ❌
| `ALL_PLAYERS` | Players in the server | ❌
| `DIRECT_TARGET` | Players in event | [Requires compatible event](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Events)
| `SELF` | Elite using power |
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

The first targets, which goes in the `Zone` part of the script, targets where the zone will show up. Setting it to `SELF` will make the zone appear on the boss, setting it to `NEARBY_PLAYERS` will set it to appear on the nearby players. One zone effect can have multiple shapes - this basically just means that if your zone is a `SPHERE` and you have several targets set, you will get several spheres.