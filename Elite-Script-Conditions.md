# Conditions

<div align="center">

Conditions allow scripters to make scripts and / or actions not run based on specific conditions.

<details> 
<summary><b>Example</b></summary>
  
<div align="left">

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

</div>

In this example, the `Example` script will only run if the elite is still alive, and will only place a dirt block 3 blocks above the elite location if that block is an air block. Individual actions can have individual conditions.

</div>

## Global settings

<div align="center">

### conditionTarget

Sets the target of the condition. 

| Condition Target | Details |
|-|:-:|
| `SELF` | Sets the condition target to be the boss running the script (default) |
| `DIRECT_TARGET` | Sets the condition target to be the target of the action |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Conditions:
      conditionTarget: SELF
      isAlive: false
```

</div>

Will only run if the boss is dead.

</details>

</div>

## Location-based conditions

<div align="center">

### locationIsAir

Sets the condition to be whether the location of the target is air.

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Conditions:
      locationIsAir: true
```

</div>

Will only run if the boss is alive and if the players are in valid air blocks (so not underwater or suffocating).
</details>

</div>

## Entity-based conditions

<div align="center">

### isAlive

Sets the condition to be whether the condition target entity is alive.

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Conditions:
      bossIsAlive: false
```

</div>

Will only run if the boss is dead.
</details>

</div>

***

<div align="center">

### hasTags

Checks if the target entity has specific tags. Scripters can assign and unassign any tag through actions and use them as conditions for later behavior. Tags are just strings (words) that you can assign to a boss.

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Conditions:
      hasTags:
      - isCool
      - hasANiceBeard
```

</div>

Will only run if the boss is alive and if the players are in valid air blocks (so not underwater or suffocating).
</details>

</div>

***

<div align="center">

### doesNotHaveTags

Same as `hasTags`, but checks if the boss does not have these values.

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Conditions:
      doesNotHaveTags:
      - isStinky
      - isSus
```

</div>

</details>