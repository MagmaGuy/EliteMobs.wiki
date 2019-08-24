# Creating custom loot

As of 5.0.0, the custom loot system has been vastly improved through the use of item tags. Another wiki page will detail how these work (from a more technical / dev perspective), while this page will detail the creation process for custom loot.

# Getting started

This guide will focus on the webapp I created for the plugin. You can find the link to that webapp by [clicking here](https://magmaguy.com/EliteMobs_Webapp.html). While it is entirely possible to write custom loot manually, I find this solution to be more reliable for most admins as it does all the strict yml formatting out for the admins.

This webapp and other resources are, as always, available on my website [https://magmaguy.com/](https://magmaguy.com/).

## Item Name (Mandatory)

This is not the name that shows up in-game, but the name that gets used by the item parser. I recommend you make this unique and name it after the custom in-game item name, without using any color codes.

## Item Type: (Mandatory)

Determines what item the custom item will be. Make sure you pick a material type from [this list](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) and write it down exactly in the same format as in that page or else it will not work.

## Item Display Name: (Mandatory)

Determines the in-game name of the item. Supports the regular Minecraft color and formatting codes like `&a`

## Item Lore: (mandatory)

Sets the in-game item lore. Can have multiple lines. Accepts color and formatting codes.

## Enchantments: (optional)

Sets the in-game enchantments. All Minecraft enchantments should be listed there. Make sure you remember to set the level of the enchantment.

## Potion Effects: (optional)

Sets the potion effects associated to the item. All Minecraft potion effects should be listed there. Make sure you remember to set the level of the potion effect. Can be applied in a variety of ways through the tags.

### Potion Effects : Apply effect to the player

Makes the potion effect associated to the item apply to the person wearing the item.

### Potion Effects : Apply effect to the enemy

Makes the potion effect apply to the living entity hit by the item.

### Potion effects: Constantly reapply effect on player

Makes the potion effect last forever as long as the player is wearing the item. Does not do anything if the entity that is set to get the potion effect is the enemy.

### Potion effects: Apply when enemy gets hit

Makes the potion effect only apply when a living entity is hit by the item*. Does not do anything if the entity that is set to get the potion effect is the enemy, as this is the only possible behavior.

## Weight (Optional)

Sets the drop chance of the item. The drop chance can by dynamic or static.

### Dynamic weight:

The item is added to the dynamic custom loot list. This loot only drops at level-appropriate mobs, preventing things such as level 2 Elite Mobs dropping god armor or level 200 Elite Mobs dropping complete garbage. This is the recommended behavior, and is what the plugin defaults to when no values are present.

### Static weight:

Any numeric value (which have to be over 1) will make the item static and be added to the static custom loot list. The value is counted as a weight under a weighted probability system. The higher the weight, the higher the chance that this item, _from all static items_ and **_not from all items in general_** will drop (for more details, please refer to the page about how the item drop mechanics work).

This specific setting was created with charms and unique items in mind. These type of utility items do not have an inherent combat worth, and are usually just a handy thing to have, as they can refill food or give players night vision. 

Please try to avoid leaving items useful to combat in this category, as it will break the item progression and potentially flood the server with easy-to-obtain powerful armor and weapons.

*Still counts if the item is just being held in the right or left hand as long as the living entity gets struck by the player.