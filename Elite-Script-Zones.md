# Zone

Zones are a little bit more complex to understand allow admins to create far more complex powers. Zones are set on each individual script, and there can only be one zone per script. Zones use targets to set where the zone will appear (usually `SELF` or `NEARBY_PLAYERS`) and allow actions to target the zone through `ZONE_FULL` and `ZONE_BORDER`. Let's go over how this works:

Requirements:
- `target`
- `shape`
- `radius`
- `height` - only when using `CYLINDER` for the shape

## shape

Sets the shape of the zone. Valid shapes:

- `CYLINDER`
- `SPHERE`
- `DOME`

<details> 
  <summary>Example</summary>

```yml
shape: CYLINDER
```
</details>

## radius

Sets the radius of the zone. 

<details> 
  <summary>Example</summary>
  
```yml
radius: 5.0
```
</details>

## height

Sets the height of the zone.

<details> 
  <summary>Example</summary>
  
```yml
height: 3.0
```
</details>

## behavior

Sets the scripts to run for players inside of the shape. This is where the magic happens.
<details> 
  <summary>Example</summary>
  
```yml
behavior: NextScript
```

Will run the script NextScript if such a script is defined inside of the boss file.
</details>

**Important!** This sets the `DIRECT_TARGET` to be the entity in the zone! Use `DIRECT_TARGET` in scripts linked through behavior to target the entity correctly!

## filter

Sets the entity type to filter in the zone. Valid values:

- `PLAYER` - Only targets players in the zone
- `ELITE` - Only targets elites in the zone
- `LIVING` - Targets all living entities in the zone

<details> 
  <summary>Example</summary>
  
  ```yml
  filter: PLAYER
  ```
  Will only include players as `DIRECT_TARGET` for the `behavior` scripts.
</details>