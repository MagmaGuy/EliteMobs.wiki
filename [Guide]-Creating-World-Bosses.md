## What are they?
World Bosses are Custom Bosses set to spawn in a specific location on a specific delay.

## What are they for?
World Bosses allow players to face a fixed challenge while knowing what the loot will be.

## What do I need to make a World Boss?
1.  **A location**. A boss room is recommended, with a roughly 15 block radius (30 blocks across) due to the Minecraft aggro range. Additionally, make sure that the terrain is protected through a worldguard region (so players can't build traps) and that the terrain can't be exploited for combat.
2. **A respawn time**. The respawn timer is essential. I don't recommend doing less than a 30 minute respawn timer or else the boss respawning will be less of an event. 1 hour is a fairly good time, but you may also want to make it so the boss respawns once per day or even once per week.
3. **An escape time**. The longer the respawn, the longer the escape time should be. Also take into account that the escape time should be long enough that people can comfortably challenge the boss. Escape timers are important if you don't want to allow players to kamikaze the boss to death. This is not mandatory, nor even recommended if you want to do massive week-long respawn bosses.
4. **A Custom Boss**. World Bosses are really just Custom Bosses with custom spawning rules. Make sure you select powers with a good raid-size combat compatibility.
5. **Interesting loot**. The big draw for the World Bosses, challenge aside, is the loot. Make sure that players can get something from it that they simply can't get from elsewhere.
6. **A theme**. A good World Boss should have a theme, with a thematic location and thematic loot.

## Custom Boss configuration options for World Bosses:
These settings go into the Custom Bosses. An extensive wiki page on those can be found on the wiki page.

### isRegionalBoss

`isRegionalBoss: true`

Sets whether the boss is a regional boss. Regional bosses are another name for World Bosses, so you want to set that to `true`.

### spawnLocation

Spawn locations should be set from in-game using the command `/em customboss [filename.yml] addSpawnLocation`.

While it is possible to manually add locations from config, I don't recommend trying to do that as it is just too easy to mess up.

<details>
<summary>Locations in configuration files (for advanced users)</summary>
The Regional Boss' config files stores all the instances of that Regional Boss in a single file by storing multiple spawn locations as well as respawn timers. In practical terms, that means that this entry:

```yml
spawnLocations:
- elitemobs_sewer_maze,-70.17178578884845,168.2,-173.17112099568718,-271.24023,64.19999:1610710903931
- elitemobs_sewer_maze,-135.02262355317436,168.2,-153.28849346821508,-98.53906,60.750263:1609026066482
- elitemobs_sewer_maze,-70.43846307626053,168.2,-174.13499832314378,-271.24023,64.19999:1610710886530
- elitemobs_sewer_maze,-130.39762674971664,168.2,-171.67396911490718,-47.532227,51.900173:1609026066482
- elitemobs_sewer_maze,-117.12782160766056,162.2,-166.40989416757444,-71.37402,-1.4997427:1610710974882
- elitemobs_sewer_maze,-105.13138759611667,168.2,-169.85898023126538,-124.34766,41.24988:1610710945331
- elitemobs_sewer_maze,-106.21847515732084,169.2,-152.3609257554766,-170.86523,21.450315:1610537606222
```

contains 7 different Regional Bosses, in different locations, and with different respawn timers. Let's break the details down, taking a look at the first Regional Boss:

```yml
- elitemobs_sewer_maze,-70.17178578884845,168.2,-173.17112099568718,-271.24023,64.19999:1610710903931
```

Since this follows the format `world,x,y,z,pitch,yaw:unixTimeStamp`, the boss is spawning in a world called `elitemobs_sewer_maze`at x = `-70.17178578884845`, y = `168.2`, z = `-173.17112099568718`, pitch = `-271.24023`, yaw = `64.19999`.

The unix timestamp stores the time, in unix time, at which the boss will respawn. This is used to store respawn times through restarts. If you wish to know what time that corresponds to, there are countless unix time to real time conversion tools you can find online. If you wish to have a specific boss respawn after a reload or restart, all you need to do it clear the `:unixTimeStamp` entry.
</details>


### spawnCooldown

`spawnCooldown: 60`

Sets how long it takes for the boss to respawn, in **minutes**. Shouldn't be under 30 minutes.

### leashRadius

`leashradius: 15`

Sets the radius from the `spawnLocation` that the World Boss go to before getting teleported back to its spawn point. This prevent players from dragging the boss to a location where it could be easier to fight it.

## Pro tips to make your World Boss not suck
1. **Actually think about how the powers on your Custom Boss compliment each other**. You don't want your boss to spend most of its time stopped because he's casting something, as that can actually make the fight really easy. You also don't want the boss to have all ranged attacks and no melee powers or the opposite unless you're designing something very specific. Playtesting is important.
2. **Health - lots of it**. That health multiplier should probably be at a solid 10 if you want people to actually group up to fight the boss.
3. **Damage - not too much**. EliteMobs are already extremely deadly by default, and the powers tend to be exponentially deadlier. Instead of boosting the damage through the ceiling, consider using powers to make the boss hit harder.
4. **Exploits, everywhere**. Make extra sure the terrain isn't exploitable. Put the boss in a closed room to prevent people from trying to snipe it from far. The arrow invulnerability power is probably extremely important for a lot of World Bosses since Minecraft mobs can't deal with getting sniped from chunks away, so if you want to allow bow attacks make sure bows can't be exploited.
5. **Know the plugin**. There's a lot of tiny tricks to beating EliteMobs, like how some powers can be countered by using shields, while others should be countered by dodging or even temporarily running away from the boss. The more you know how the powers work and how they're countered, the better the bosses you make will be.