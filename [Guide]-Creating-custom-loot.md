# Creating custom loot

As of 7.1.0 the item system has changed to a new and improved format. What follows below is a guide on how to create custom items manually. A webapp will be made available soon to make this process easier.

# Example item

Firstly, you need to know where to find the custom items. All EliteMobs custom items are in the ~/EliteMobs/customitems folder (where ~ is whatever your plugin directory is). 

Each item is stored as its own file, meaning that if you want to create new items you'll need to create a new file and upload it to this directory. I recommend you following the naming format (meaning names_are_lowercase_and_separated_with_underscores.yml).

For this example, I am calling our theoretical item's configuration file `test_item.yml`.

Here are the contents of our `test_item.yml`:

```yml
isEnabled: true
material: WOODEN_AXE
name: '&4Test item'
lore:
- This is a cool item
- It has cool lore
enchantments:
- DAMAGE_ALL,10
- FLAMETHROWER,1
potionEffects:
- FAST_DIGGING,0,self,onHit
- POISON,0,target,onHit
- GLOWING,0,self,continuous
dropWeight: dynamic
scalability: scalable
itemType: custom
```

## isEnabled

`isEnabled` enables or disables the item from dropping. This won't affect items already dropped.

## material

`material` sets the item material. ***All material names are derived from the spigot API***. You can find the list of valid material names [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).

## name

`name` sets the in-game name of the item. ***If you want to use color codes, make sure you surround your name with '' (such as `'&2Test'`)***

## lore

`lore` sets the lore of the item. ***Please follow the same color coding rules as the ones for `name` if you want to use color codes.*** Lore can have an arbitrary amount of lines, from 0 to whatever Minecraft's limit is.

## enchantments

`enchantments` sets the enchantments on the item. The correct format for these is:

* `enchantmentName,enchantmentLevel`

The list of valid enchantment names can be found in the `~/EliteMobs/enchantments` directory. ***This includes both vanilla and custom enchantments, such as the flamethrower, critical strikes, hunter and meteor shower custom enchants***.

Currently, the following are valid custom enchantments:
```
CRITICAL_STRIKES
DRILLING
FLAMETHROWER
HUNTER
ICE_BREAKER
METEOR_SHOWER
```

Please note that Elite Protection, Elite Sharpness and Soulbind have their own assignment logic and should never be assigned in a custom item. Read the wiki entries for those custom enchantments to understand why.

The minimum enchantment level is ***1***. Just like vanilla, some enchantments stop scaling after a certain level. Additionally, some enchantments may break beyond certain limits due to vanilla restrictions.

## potionEffects

`potionEffects` sets which potion effects will be in the item. The correct format for these is:

* `potionEffectName,potionEffectLevel,affectedEntity,applicationMethod`

The list of valid potion effects can be found in the `~/EliteMobs/potionEffects` directory. Currently no custom potion effects exist.

The minimum potion effect level is ***0***, meaning that 0 is actually 1 (and 1 is actually 2, so on). This is due to how Minecraft does potion effects. Using values beyond vanilla limits is not recommended as Minecraft tends to become extra glitchy when you attempt to do it.

### affectedEntity

`affectedEntity` sets whether the player or the entity hit by the player are affected by the potion effect. The valid options for these are:

* ***`self`***

* ***`target`***

All potion effects can be applied either to the player or their target. This means that the following two examples are possible:

* Example 1: `POISON,0,target,onHit`

Where the entity hit by the player who has this enchantment on their weapon will be poisoned.

* Example 2: `HEAL,0,target,onHit`

Where the entity hit by the player who has this enchantment on their weapon will be healed.

***Please note that the `target` key will only work for held items.*** This means that a worn helmet with a `target` potion effect will do nothing upon hit, but will do something if the players is holding it when they hit an enemy. ***As such, the `target` keyword should be reserved for weapons or for charms*** (items you want players to hold in offhand during combat).

### applicationMethod

`applicationMethod` sets when the effect is applied. The valid options for these are:

* ***`onHit`***

* ***`continuous`***

Enchantments applied `onHit` will only be activated for a short duration of time upon hitting an entity. Some potion effects may have custom cooldowns to prevent exploits, such as the `HEAL` potion effect. Meanwhile, potion effects applied with the `continuous` key will continuously get reapplied for as long as the player holds or wears the item - but much like the `onHit` key, some potion effects may have custom cooldowns to prevent exploits.

***Please note: The following combinations of keywords are not possible***

* ***`potionEffect:level:target:continuous`***

This will default to applying the effect on hit only.

 ## dropWeight

`dropWeight` sets, in part, the loot table this item belongs to. The valid options for these are:

* ***`dynamic`***

* Any positive number (I recommend keeping them between `1-10`).


***


***Before going into further detail regarding how these work, a quick note on EliteMobs loot tables:*** EliteMobs has five different loot tables by default - `proceduralItemDropWeight`, `weighedItemDropWeight`, `fixedItemDropWeight`, `limitedItemDropWeight` and `scalableItemDropWeight`. When a player kills an Elite Mob, EliteMobs does picks at random based on a weighed probability which you can configure on `ItemSettings.yml` with the following values:

```yml
proceduralItemDropWeight: 90.0
weighedItemDropWeight: 1.0
fixedItemDropWeight: 10.0
limitedItemDropWeight: 3.0
scalableItemDropWeight: 6.0
```

Weighed probability means items with a larger weight have a proportionately larger chance of being the one picked. This essentially means that by default the procedural items get dropped 90% of the time, whereas the scalable items only get dropped 6% of the time (as the sum of all the weights adds up to 100).

***

If the item is dynamic, the plugin will judge how good the item is and only drop it when the mob killed is of an appropriate level. ***This is the ideal keyword for items meant for combat, such as weapons or armor!***

If the item has a numeric value - henceforth called ***weight*** -, it will drop when the `weighedItemDropWeight` is randomly selected, and when the item gets picked from among all of the weighed item. If the item is "heavier", meaning that it has a larger numeric value, it will drop more often among the weighed items, but will not increase the overall drop rate of weighed items. If it is too heavy, it may make other weighed items nearly impossible to obtain. As such, make sure you look at the weights of other items before picking a weight for your item. Most default weighed items have a weight of ***1***. ***Most important of all, these items will drop at any time! Do not use the weight system for combat items.*** You may accidentally give players a sword that is excessively good or excessively bad, as these items are as likely to drop from a level 1 zombie as from a level 1,500 wither skeleton. If you are making a combat item, use the `dynamic` keyword. If you want a passive bonus held in the offhand, following the charm system, use the weighed system.

## scalability

`scalability` sets how the item scales. ***Please note that all items with a non-dynamic `dropWeight` automatically get a static `scalability`***. The valid options for these are:

* ***`fixed`***

* ***`limited`***

* ***`scalable`***

`fixed` scalability items only ever drop exactly as they are in the configuration file. As such, they will very rarely ever drop, as very few elite mobs will be judged by EliteMobs to have the exact right level range to drop an item of this tier.

***

***A quick note on enchantment nomenclature:*** All weapon and armor items have a `main enchantment` - this is sharpness for swords/axes, power for bows and protection for all armor - and all other enchantments are `secondary enchantments`

***

`limited` scalability items have the options set in the configuration file as their maximum values. This means that their `main enchantment` will go up to whatever is set in the configuration file. This means that the maximum tier of the item is variable, which in turn means that these items will show up far more frequently than `fixed` scalability items - ***but won't show up after a tier***, as the mobs will be too high level to warrant dropping a low tier weapon or piece of armor. The `secondary enchantments` will be randomized on drop, and only scale up to what is set in the configuration file (though they may limited by the max tier of the item, meaning that if the item is low tier they may never have all of the `secondary enchantments` simultaneously).

`scalable` scalability ***is the recommended option for custom items***. The `main enchantment`, when present in the custom item, will scale to the globally defined enchantment limit, meaning that the item can drop at nearly any time, only having lower tier limit in the material's tier. These items will always drop with the appropriate `main enchantment`, meaning that level 100 elite mobs may drop it with the `main enchantment` at level 5, whereas by level 1000 they will drop it at level 95. `Secondary enchantments` are also only limited by global settings.

In the case of our `test_item.yml` example, a level 1 Elite Zombie would drop it with no enchantments on it, only having the potion effects, name and lore in it. However, a level 1,500 Elite Zombie would drop it with Sharpness 5, Elite Sharpness 95 and Flamethrower 1 - as these are the limits of these enchantments.

## itemType

`itemType` is used to limit where an item may appear. The valid options for these are:

* ***`custom`***

* ***`unique`***

`custom` itemType means that the item is simply a custom item, and may drop from any Elite Mob and be purchased at the custom item shop.

`unique` itemType means that the item can not be looted from Elite Mobs, and can not be purchased from the custom item shop. This is recommended for items that are meant to be obtained exclusively from Custom Bosses (as is the case with the Meteor Shower Scroll and Zombie King's Axe).

## customModelID

`customModelID` allows you to set a custom model from any custom pack for your item. The correct syntax is as follows:

`customModelID: 1` (the number depends on what you want it to be based on your custom data pack)

Instruction are not provided here on how to create data packs. There are hundreds of guides on how to do that online. Please don't ask support rooms about it, we're not good at making data packs.

## permission

`permission: your.permission` allows you to set a permission which the player will be required to have in order to drop the item. This will not work correctly if you are not using the Soulbind enchantment.

# Simplified item creation

All fields are not mandatory when creating items. If an item has no `dropWeight` defined, it defaults to `dynamic`. If an item has no `scalability` defined, it defaults to `scalable`. If an item has no `itemType` defined, it defaults to `custom`. This means that, by default, if these fields are not present, EliteMobs uses the recommended settings for combat items. This also means that our `test_item.yml` item can be simplified to be the following:

```yml
isEnabled: true
material: WOODEN_AXE
name: '&4Test item'
lore:
- This is a cool item
- It has cool lore
enchantments:
- DAMAGE_ALL,10
- FLAMETHROWER,1
potionEffects:
- FAST_DIGGING,0,self,onHit
- POISON,0,target,onHit
- GLOWING,0,self,continuous
````