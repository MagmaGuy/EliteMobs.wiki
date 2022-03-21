Elitemobs' powers are split into different categories:

* **Offensive powers**: powers that add to the attacking potential of the mob
* **Defensive powers**: powers that add to the defensive potential of the mob
* **Miscellaneous powers**: powers that add mechanics that fit neither of the above categories
* **Major powers**: powers specific to a mob type
* **Boss powers**: powers that don't get applied automatically and that only custom bosses can have

A new power is added to a mob every **10 tiers**, following this logic:

* tier 10: +1 defensive power
* tier 20: +1 offensive power
* tier 30: +1 miscellaneous power
* tier 40: +1 major power (if available)
* tier 50: +1 defensive power
* tier 60: +1 offensive power
* tier 70: +1 miscellaneous power
* tier 80: +1 major power (if available)

As such, a tier 80 elite mob has the maximum amount of powers, with 2 defensive, 2 offensive, 2 miscellaneous and a maximum of 2 major powers.

**Keep in mind that all offensive, defensive and miscellaneous powers have a corresponding item. These are the items that float around the elites.** Since these are customizable on each power configuration file, I won't list them here.

***


Here's a short explanation of what the powers do:

**Please note the following**: There's a lot more to these powers than what's just listed here, these are only simplified explanations of what they do - I won't go into detail about power cooldowns or power block despawning.

# Defensive powers

* **Invisibility**: Makes the elite invisible (creepers can't have this one)
* **InvulnerabilityArrow**: Makes the elite immune to arrows
* **InvulnerabilityFallDamage**: Makes the elite immune to fall damage
* **InvulnerabilityFire**: Makes the elite immune to fire damage of any kind
* **InvulnerabilityKnockback**: Drastically reduces the amount of knockback the elite takes when hit
* **ShieldWall**: Spawns a wall of shields in 3 cardinal directions around the boss. These shields have their own health which scales with boss level and go away if enough damage is dealt.

# Offensive powers

* **AttackArrow**: Makes the elite fire an arrow on an interval
* **AttackBlinding**: Makes the elite apply the blinding potion effect to the target
* **AttackConfusing**: Makes the elite apply the confusing potion effect to the target
* **AttackFire**: Makes the elite set the target on fire when they hit them
* **AttackFireball**: Makes the elite fire a fireball at the target
* **AttackFreeze**: Applies a very high slow potion effect and spawns a ice block at the target's location on hit
* **AttackGravity**: Applies the levitation potion effect to the target on hit
* **AttackLightning**: Makes the elite shoot lightning at nearby players
* **AttackPoison**: Poison's the elite's target on hit
* **AttackPush**: Adds knockback to the elite's attacks
* **AttackVaccuum**: Pulls the elite's target towards it (the opposite of knockback)
* **AttackWeakness**: Adds the weakness potion effect to players attacked by the entity
* **AttackWeb**: Spawns a web block at the player's location
* **AttackWither**: Adds the wither effect to the elite's attacks~
* **AttackFireworks**: Fires fireworks when the boss attacks. The fireworks have arrows.
* **ArrowRain**: Makes arrows rain.

# Miscellaneous powers

* **BonusLoot**: Adds 1 extra guaranteed loot item to the elite's loot table
* **Corpse**: Spawns a bone block at the elite's location upon their death
* **Implosion**: Pulls nearby entities towards it on death
* **MoonWalk**: Adds the jump boost potion effect to the elite
* **MovementSpeed**: Adds the speed boost potion effect to the elite
* **Taunt**: Makes the entity say various taunts during combat
* **GroundPound**: Makes the boss jump high then knock everyone back on landing

# Major powers

## Skeleton

* **SkeletonPillar**: Spawns two pillars around the skeleton which deal damage to players that stand in their path. Also plays Megalovania.
* **SkeletonTrackingArrow**: Makes the elite shoot slow arrows that track the player's movement

## Zombie

* **ZombieBloat**: Spawns a Giant at the zombie's location, pushing all nearby entities back when it appears
* **ZombieFriends**: Spawns reinforcements with special dialog
* **ZombieNecronomicon**: Makes the elite stop and start summoning the zombienecronomicon mobs. The elite will continue spawning them until there are 10 concurrently alive. Once the summoner is killed, all summoned mobs die.
* **ZombieParents**: Spawns reinforcements with special dialog

## Blaze

* **Tracking fireball**: fires a slow fireball at nearby players that will follow them. If hit, the fireball will track and hit the boss instead.

## Ender Dragon
* **EnderDragonDiscorFireballs**: Spawns fireballs that rotate around the boss before they fire off
* **EnderDragonEmpoweredLightning**: Fires lightning all around the boss with huge destruction capability if explosions are enabled. Explosion damage regenerates after 2 minutes.
* **EnderDragonShockwave**: Blasts everyone and even terrain away from the boss.
* **EnderDragonTornado**: Fires a tornado in a random direction, blasting players away and destroying the terrain
* **EnderDragonAimedFireball**: Fires a fireball at players below
* **EnderDragonArrowBombardment**: Drops arrows in a straight line
* **EnderDragonEnderFireballBombardment**: Drops ender fireballs in a line
* **EnderDragonEndermiteBobmarment**: Drops elite endermite reinforcements in a line
* **EnderDragonFireballBombardment**: Drops fireballs in a lina
* **EnderDragonPotionBombardment**: Drops potions in a line

# Boss Powers

* **BulletHell**: Teleports the boss to the air and makes it shoot tracking arrows to all nearby players. Use of shields is recommended to beat it.
* **FlamePyre**: Makes the boss damage all nearby entities with a massive fire attack. Run or die. You can tell it's coming by the black smoke particles.
* **Flamethrower**: Makes the boss shoot a flamethrower towards a nearby player target. Dodge or die. You can tell it's coming by the black smoke particles.
* **GoldExplosion**: Fires gold nuggets in all directions in a short radius around the boss. Run or die. You can also use a shield to avoid it. You can tell it's coming by the smoke particles.
* **GoldShotgun**: Fires gold nuggets shotgun-style at a nearby player. Dodge or die. You can also use a shield to avoid it. You can tell it's coming by the smoke particles.
* **HyperLoot**: Drops 10 pieces of guaranteed loot, also boosts the economy drops.
* **MeteorShower**: Spawns fireballs that shoot down from the sky at random around the boss. Run or die.
* **SpiritWalk**: Makes the boss "spiritwalk" to a nearby location if it's been hit more than a certain amount of times without dealing any damage itself.
* **SummonEmbers**: Summons the embers custom boss
* **SummonRaug**: Summons the raug custom boss
* **SummonTheReturned**: Summons the returned custom boss
* **BonusCoins**: Drops bonus coins
* **ChannelHealing**: Makes the boss channel healing to the nearest boss when they're below max health
* **DeathSlice**: Creates a pizza-shaped damage area on the floor that damages players who stand in the particles
* **Firestorm**: Creates a series of fire pillars randomly around the boss
* **FireworksBarrage**: Fires lots of fireworks when the boss gets damaged. This is just visual.
* **FrostCone**: Fires snowballs in a cone, freezing players who get hit
* **LightningBolts**: Fires lightning bolts in a line
* **PhotonRay**: Fires a ray towards players that bounces on walls
* **PlasmaBlaster**: Fires green particle projectiles at players
* **ThunderStorm**: Fires lightning randomly around the boss