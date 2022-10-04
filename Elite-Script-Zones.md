# Zone

Zones are a little bit more complex to understand allow admins to create far more complex powers. Zones are set on each individual script, and there can only be one zone per script. Zones use targets to set where the zone will appear (usually `SELF` or `NEARBY_PLAYERS`) and allow actions to target the zone through `ZONE_FULL` and `ZONE_BORDER`. Let's go over how this works:

Requirements:
- `target` - In the case of `EFFECT_ZONE`, **target defines where the zone will appear**.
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
  
  
## track

Sets whether the region will follow the target or stick to the location it first landed on.

<details> 
  <summary>Example</summary>
  
  ```yml
  track: false
  ```
</details>
  
  
<details> 
  <summary>Advanced configuration hints</summary>
  

Imagine that you want a zone that initially tracks players around, then stops for a couple of seconds, then does damage. You may think it is impossible, but all you need to do is understand how to script it.

Here is how I would recommend doing it:

1) Create your first script. Create an `EFFECT_ZONE` action set to track the target of `NEARBY_PLAYERS` with whatever range you want. Make sure the `EFFECT_ZONE` has the warning particles you want and that it repeats as often as you feel is adequate by using `repeatEvery`and `times`. Make sure it triggers when you want it to trigger, and that it has the cooldown values you want.
2) Create a `RUN_SCRIPT` action. Set the `wait` value to be equal to the duration of your warning `EFFECT_ZONE` from the first step. At the end of that script call the script in the next step.
3) Create your second script. Create another `EFFECT_ZONE`. Do not give it any triggers - you will be calling this one with the `RUN_SCRIPT` from step 2. Give it some warning particles, possibly the same from step 1, and make sure once again that it repeats for as many times as you feel to be adquate. Now, make sure that it does not track.
4) Add another action to your second script. It's going to be another `EFFECT_ZONE`. Make sure you wait for as long as the action in step 3 takes to do, and then start yet another repeating task. This time, make the particles different to show that they are going to be doing damage.
5) Add one last action to your second script. It's your last `EFFECT_ZONE`. Do the same as in step 4, but make sure that the intervals fit with dealing damage. Particles usually run more frequently than damage ticks as spamming damage is rarely a good idea and particles have a very short duration. On the behavior of this `EFFECT_ZONE`, call the script on step 6.
6) Finally, create your third script. Just put one `DAMAGE` action on there. Set your multiplier and you're done! An advanced power that initially tracks players, then stops for a short while before doing damage for a period of time.

Obviously, this can be used for far more creative things as well.
</details>

## particles

Sets the particles to spawn in the `EFFECT_ZONE` to indicate its existance. This is a special format since particles can have several options, and in the future will be used for other action types as well. Example:

It has the following sub-fields:
- `x` Sets the x offset of the particle
- `y` Sets the y offset of the particle
- `z` Sets the z offset of the particle
- `amount` Sets the amount of particles per block of the shape
- `speed` Sets the speed of the particle
- `particle` Sets the particle type, as defined in the Spigot API

<details> 
  <summary>Example</summary>
  
```yml
particles:
  x: 0.1
  y: 0.1
  z: 0.1
  particle: FLAME
  speed: 0.01
  amount: 1
```
</details>

## Example

Example of a zone:

<details> 
  <summary>Example</summary>
  
```yml
- action: EFFECT_ZONE
  shape: CYLINDER
  radius: 5.0
  height: 3.0
  particles:
    x: 0.1
    y: 0.1
    z: 0.1
    particle: SOUL
    amount: 1
  behavior:
  - NextScript
```
</details>
