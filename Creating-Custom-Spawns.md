# What are Custom Spawns?

Custom Spawns are used by Events and global reiforcements to set how, where and when an event should spawn the boss for that event.

# Creating Custom Spawns

Custom Spawns go into the `customspawns` folder. One Custom Spawn can be used by several events at the same time, so you don't have to create one per event.

Here is an example Custom Spawn:

```yaml
isEnabled: true
validWorldTypes:
- NORMAL
- CUSTOM
bypassWorldGuard: false
isSurfaceSpawn: true
```

## Mandatory fields

There are no mandatory fields. If no fields are defined, the configuration will assume the boss can instantly spawn anywhere.

## Optional fields

### `isEnabled`

`isEnabled` Sets whether the Custom Spawn is enabled.

### `lowestYLevel`

`lowestYLevel` Sets the lowest Y level a Custom Boss will spawn at. Example: `lowestLevel: 64`

### `highestYLevel`

`highestYLevel` Sets the highest Y level a Custom Boss will spawn at. Example: `highestYLevel: 100`

### `validWorlds`

`validWorlds` Sets the list of worlds a Custom Boss will be able to spawn in. Example:

```yaml
validWorlds:
- world
- world_nether
```

### `validWorldEnvironment`

`validWorldEnvironment` Sets the list of valid world types, [as defined by the Spigot API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/WorldType.html), in which the boss can spawn. Example:

```yaml
validWorldTypes:
- NORMAL 
```

### `validBiomes`

`validBiomes` Sets the list of valid biomes, [as defined by the Spigot API](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html), in which the boss can spawn. Example:

```
validBiomes:
- PLAINS
```

### `earliestTime`

`earliestTime` Sets the earliest time of the day, in ticks, at which a boss can spawn. Example: `earliestTime: 100`

### `latestTime`

`latestTime` Sets the latest time of the day, in tick, at which a boss can spawn. Example: `latestTime: 20000`

### `moonPhase`

`moonPhase` Sets the phase of the moon at which the boss can spawn. Example: `moonPhase: FULL_MOON`

Valid options: `FULL_MOON` , `WANING_GIBBOUS` , `LAST_QUARTER` , `WANING_CRESCENT` , `NEW_MOON` , `WAXING_CRESCENT` , `FIRST_QUARTER` , `WAXING_GIBBOUS`

### `bypassWorldGuard`

`bypassWorldguard` Sets whether the boss spawn can bypass worldguard / world protections. Example: `bypassWorldGuard: true`

### `canSpawnInLight`

`canSpawnInLight` Sets whether the boss can spawn in lit locations. Example: `canSpawnInLight: true`

### `isSurfaceSpawn`

`isSurfaceSpawn` Sets whether the boss should spawn at the surface. Example: `isSurfaceSpawn: true`

### `isUndergroundSpawn`

`isUndergroundSpawn` Sets whether the event should spawn at the underground. Example: `isUndergroundSpawn: true`