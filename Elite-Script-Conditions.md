# Conditions

Conditions limit whether the script will run after getting called by the event. Conditions are special because they can also be inserted anywhere in the actions directly, meaning that you can have one set of conditions for the whole script but also individual conditions for specific actions.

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
