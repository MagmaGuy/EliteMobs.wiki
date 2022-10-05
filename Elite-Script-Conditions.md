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
      target: DIRECT_TARGET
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

## bossIsAlive

Sets the condition to be whether the boss is alive.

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

## Mixed example:

Like previously mentioned, you can put conditions both for the entirety of a script or just for a specific condition. Here's an example of both:

<details> 
  <summary>Example</summary>
  
```yml
eliteScript:
  Example:
    Conditions:
      bossIsAlive: true
    Actions:
      - action: MESSAGE
        target: ALL_PLAYERS
        sValue: "Hello!"
        Conditions:
          locationIsAir: true
```
Will only run if the boss is alive and if the players are in valid air blocks (so not underwater or suffocating).
</details>
