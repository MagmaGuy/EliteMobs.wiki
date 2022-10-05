# EliteMobs Scripting system

The following page covers how to Create Elite Scripts!

This is an advanced feature and requires some in-depth knowledge of EliteMobs.

**Note: Elite Scripts can be added as power files or to custom boss files!** If used as power files, you can add them as normal powers to bosses using the `powers` configuration setting of Custom Bosses, as per usual.

## Adding an EliteScript

To start adding an EliteScript to a boss, add the following entry to the boss file:

```yml
eliteScript:
```

**Note: The following is extremely case and space sensitive! Make sure your spaces, line breaks and overall formatting matches the examples!**

Now that you have your script start declared, you can add your specific script. For this example, we're going to create a script called `Example`:

```yml
eliteScript:
  Example:
```

EliteScripts have 5 different sections: `Events`, `Conditions`, `Zones`, `Actions` and `Cooldowns`. Only `Actions` are mandatory.

Let's take a look at a simple example:

```yml
eliteScript:
  Example:
    Events:
    - EliteMobDamagedByPlayerEvent
    Actions:
    - action: PUSH
      target: SELF
      vValue: 0,.3,0
    Cooldowns:
      local: 60
      global: 20
```

This script makes an elite jump up when hit by a player, and will not do so again for 3 seconds (and will stop other powers from triggering for 1 second).

Now that you know the general format of how scripts are structured, it's time to learn what you can do with each section!

----

# [Events](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Events)

Click on the link above to learn how to use events!
 
# [Targets](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets)

Click on the link above to learn how to use targets!

# [Actions](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Actions)

Click on the link above to learn how to use actions!

# [Zones](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Zones)

Click on the link above to learn how to use zones!

# [Conditions](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Conditions)

Click on the link above to learn how to use conditions!

# [Cooldowns](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Cooldowns)

Click on the link above to learn how to use cooldowns!

----

## Adding multiple EliteScripts

You can have multiple actions on an event, but what if you want multiple scripts on the same boss? This is as simple as creating a new script entry! Let's take a look at a complex power:

<details> 
  <summary>Complex power</summary>
  
```yml
eliteScript:
  CylinderEffect:
    Events:
    - EliteMobDamagedEvent
    Actions:
    - action: RUN_SCRIPT
      times: 10
      repeatevery: 20
      scripts:
      - Cylinder
    Cooldowns:
      local: 600
      global: 300
  Cylinder:
    Actions:
    - action: EFFECT_ZONE
      target: SELF
      radius: 5.0
      times: 12
      shape: CYLINDER
      repeatevery: 5
      height: 1
      particles:
      - particle: SMOKE_NORMAL
    - action: EFFECT_ZONE
      wait: 60
      target: SELF
      radius: 5.0
      times: 80
      shape: CYLINDER
      repeatevery: 5
      height: 1
      particles:
      - particle: EXPLOSION_NORMAL
      - particle: SOUL
    - action: EFFECT_ZONE
      wait: <
      target: SELF
      radius: 5.0
      times: 20
      shape: CYLINDER
      repeatevery: 20
      height: 3
      filter: PLAYER
      behavior:
      - CylinderDamage
  CylinderDamage:
    Actions:
    - action: DAMAGE
      multiplier: 10.0
    - action: POTION_EFFECT
      target: DIRECT_TARGET
      potionEffectType: SLOWNESS
      amplifier: 1
      duration: 60
```
</details>

This complex script does a lot of things. Only one of the scripts has an event: the CylinderEffect. This script runs the Cylinder script every second for 10 seconds.

The cylinder script runs 3 `EFFECT_ZONE` on the boss. The all `EFFECT_ZONE` create a cylinder of 5 radius and 1 height. The first one just does SMOKE_NORMAL particles for 3 seconds, and is used as a warning. The other two `EFFECT_ZONE` wait for 3 seconds before activating. Once activated, for 10 seconds, they will do visual effects that indicate the damage phase is running, and apply damage with a 10x damage multiplier from the damage baseline of the boss. Additionally, they will also apply slowness 2 to the player for 1 second for as long as the player is in the `EFFECT_ZONE`.