# Zone

Zones are a little bit more complex to understand allow admins to create far more complex powers. Zones are set on each individual script, and there can only be one zone per script. Zones use targets to set where the zone will appear (usually `SELF` or `NEARBY_PLAYERS`) and allow actions to target the zone through `ZONE_FULL` and `ZONE_BORDER`. Let's go over how this works:

Requirements:
- `target`
- `shape`
- `radius`
- `borderRadius` - only when using `ZONE_BORDER`
- `height` - only when using `CYLINDER` for the shape

## shape

Sets the shape of the zone. Valid shapes:

| Shape Type | Details | Animatable |
|--------------|:-----------:|:-----------:|
| `CYLINDER` | Cylindrical shape | ❌ |
| `SPHERE` | Spherical shape | ❌ |
| `DOME` | Dome shape (half sphere) | ❌ |
| `STATIC_RAY` | A fixed line between two points | ❌ |
| `ROTATING_RAY` | A rotating line between two points | ✅ |
| `TRANSLATING_RAY` | A line that moves between two initial points to two final points | ✅ |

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

## borderRadius

Sets the radius of the border. This is a special value for scripters wishing to use ZONE_BORDER. `borderRadius` creates a second shape which is subtracted from the original shape. This means that if you want a border with a thickness of 1 block and you have `radius: 10` then you should have `borderRadius: 9`. If you want a thickness of 2 blocks, use `borderRadius: 8`.

<details> 
  <summary>Example</summary>
  
```yml
radius: 5.0
borderRadius: 4.0
```

Creates a zone that is 5 blocks in radius and whose ZONE_BORDER is 1 block thick.
</details>

## height

Sets the height of the zone.

<details> 
  <summary>Example</summary>
  
```yml
height: 3.0
```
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