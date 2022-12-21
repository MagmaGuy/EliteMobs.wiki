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
      isAlive: true
      Target:
        targetType: SELF
    Actions:
    - action: PLACE_BLOCK
      Target:
        targetType: DIRECT_TARGET
      duration: 20
      material: DIRT
      offset: 0,3,0
      Conditions:
        locationIsAir: true
        Target:
          targetType: ACTION_TARGET
    Cooldowns:
      local: 60
      global: 20
```

</div>

In this example, the `Example` script will only run if the elite is still alive, and will only place a dirt block 3 blocks above the elite location if that block is an air block. Individual actions can have individual conditions.

</details>

## Special target type

Conditions can be set for an entire script of for individual actions. 

Additionally, conditions use the same [script target](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets) system as script actions and script zones.

When checking the conditions of locations or entities for script actions, you will probably either want to target the status of the boss through `targeType: SELF` or the status of the location or entity that the actions is about to affect through the special `targetType: ACTION_TARGET`. Note again that this will only work for actions and not scripts.

If the conditions are checked for a block or entity obtained through `targetType: ACTION_TARGET` and the target does not match the conditions, that specific target will be skipped for the action. If there are no other targets, the action will not happen. If some of the targets are valid, the action will happen for them.

However, if the `targetType` is anything other than `ACTION_TARGET` and the conditions are not met, the action will not run for any of the targets, even if other targets are still valid.

</div>

***

## Location-based conditions

<div align="center">

### locationIsAir

Sets the condition to be whether the location of the target is air.

| Key | Details | Values |
|-|:-:|:-:|
| `locationIsAir` | Sets to check if the location is an air block (or the opposite).  | `true` / `false` |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Conditions:
      locationIsAir: true
      Target:
        targetType: SELF
        offset: "0,3,0"
```

</div>

Check if the location 2 blocks above where the boss is standing is air.

</details>

</div>

<div align="center">

***

### isOnFloor

Checks if the location is on the floor. This means the block at the location is not solid, but the block below it is solid.

| Key | Details | Values |
|-|:-:|:-:|
| `isOnFloor` | Sets to check if the location is a floor location (or the opposite).  | `true` / `false` |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Conditions:
      isOnFloor: true
      Target:
        targetType: SELF
```

</div>

Will only run if the boss is on the floor.
</details>

</div>

## Entity-based conditions

<div align="center">

### isAlive

Sets the condition to be whether the condition target entity is alive.

| Key | Details | Values |
|-|:-:|:-:|
| `isAlive` | Sets to check if the entity is alive (or dead).  | `true` / `false` |

<details> 
<summary><b>Example</b></summary>

<div align="left">

```yml
eliteScript:
  Example:
    Conditions:
      isAlive: false
      Target:
        targetType: SELF
```

</div>

Will only run if the boss is dead.

</details>

</div>

***

<div align="center">

### hasTags

Checks if the target entity has specific tags. Scripters can assign and unassign any tag through actions and use them as conditions for later behavior. Tags are just strings (words) that you can assign to a boss.

| Key | Details | Values |
|-|:-:|:-:|
| `hasTags` | Sets to check if the entity has a list of tags.  | List of strings |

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
      Target:
        targetType: SELF
```

</div>

Will only run if the boss has the tags "isCool" and "hasANiceBeard"

</details>

</div>

***

<div align="center">

### doesNotHaveTags

Same as `hasTags`, but checks if the boss does not have these values.

| Key | Details | Values |
|-|:-:|:-:|
| `doesNotHaveTags` | Sets to check if the entity does not have a list of tags.  | List of strings |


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
      Target:
        targetType: SELF
```

</div>

Will only run if the boss does not have the tags "isStinky" and "isSus".

</details>