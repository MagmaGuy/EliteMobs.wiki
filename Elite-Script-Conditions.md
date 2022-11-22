# Conditions

Conditions can be used to set if a script or action will run or not. Here's an example:

```yml
eliteScript:
  Example:
    Events:
    - EliteMobDamagedByPlayerEvent
    Conditions:
      bossIsAlive: true
    Actions:
    - action: PLACE_BLOCK
      Target:
        targetType: DIRECT_TARGET
      duration: 20
      material: DIRT
      offset: 0,3,0
      Conditions:
        locationIsAir: true
    Cooldowns:
      local: 60
      global: 20
```

In this example, the `Example` script will only run if the elite is still alive, and will only place a dirt block 3 blocks above the elite location if that block is an air block. Individual actions can have individual conditions.

## conditionTarget

Sets the target of the condition. 

Conditions use simplified targets, and only have two settings: `SELF` and `DIRECT_TARGET`.

**In this case, `DIRECT_TARGET` is always the same as the target from the action!** As such, it should only ever be used when appropriate.

`SELF` is the boss running the power. The default is `SELF`.

This allows scripters to check the status of a boss before running actions on players, among other things.

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Conditions:
      conditionTarget: SELF
      isAlive: false
```
Will only run if the boss is dead.
</details>

## isAlive

Sets the condition to be whether the condition target entity is alive.

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Conditions:
      bossIsAlive: false
```
Will only run if the boss is dead.
</details>
  
## locationIsAir

Sets the condition to be whether the location of the target is air.

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Conditions:
      locationIsAir: true
```
Will only run if the boss is alive and if the players are in valid air blocks (so not underwater or suffocating).
</details>

## hasTags

Checks if the target entity has specific tags. Scripters can assign and unassign any tag through actions and use them as conditions for later behavior. Tags are just strings, or words, that you can assign to a boss.

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Conditions:
      hasTags:
      - isCool
      - hasANiceBeard
```
Will only run if the boss is alive and if the players are in valid air blocks (so not underwater or suffocating).
</details>

## doesNotHaveTags

Same as `hasTags`, but checks if the boss does not have these values.

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Conditions:
      doesNotHaveTags:
      - isStinky
      - isSus
```