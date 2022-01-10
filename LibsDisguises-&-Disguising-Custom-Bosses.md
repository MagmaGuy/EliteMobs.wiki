# What's LibsDisguises?

LibsDisguises is a plugin that allows servers to disguise any entity as any other type of entity. As an example, you can disguise players as sheep, or disguise sheep as players.

There is a [free](https://www.spigotmc.org/resources/libs-disguises-free.81/) and a [premium](https://www.spigotmc.org/resources/libs-disguises.32453/) version to LibsDisguises. LibsDisguises was created and is maintained by other developers, so please don't ask for support for it in EliteMobs support sections.

# How can I disguise a custom boss as a player?

To disguise a custom boss (or a regional boss) as a player, all you need to do is add the following line to the boss config file:

```yml
disguise: player:name
```

As an example, if you want to disguise a boss as my player's skin, the configuration line would look like:

```yml
disguise: player:magmaguy
```

# How can I disguise an entity as a player skin, but not necessarily a player?

This is the most flexible way of disguising an entity as a player, as it allows admins to use online skins or even create their own to disguise a boss. It is also a little bit more complex to do.

For the sake of simplicity, the examples listed here assume you are going to use a skin available online. Libsdisguises provides different ways of deserializing skins, including one where you put your own custom skin in their folder. Check their documentation if you don't wish to use a skin already available online.

### 1\. Setting the disguise

For the disguise, you will want to do something like this:

```yaml
disguise: custom:your_unique_skin_name
```

# How can I disguise a custom boss as another type of entity?

To disguise a custom boss (or a regional boss) as another type of entity, all you need to do is add the following line to the boss config file:

```yml
disguise: ENTITY_TYPE
```

As an example, if you want your custom boss to be disguised as a sheep, you'd do:

```yml
disguise: SHEEP
```

# How can I disguise a custom boss with a custom disguise?

To disguise a custom boss (or a regional boss) as a custom LibsDisguises entity, you need to create the LibsDisguises disguise first.

Once that's done, the correct syntax is:

```yml
disguise: custom:you_custom_disguise_name
```

# Valid disguises

There is no official list of valid entity types, but here's an unofficial list that should work at the time of writing this (August 3rd 2020)

```
    ARMOR_STAND
    ARROW
    BAT
    BLAZE
    BOAT
    CAT
    CAVE_SPIDER
    CHICKEN
    COD
    COW
    CREEPER
    DOLPHIN
    DONKEY
    DRAGON_FIREBALL
    DROWNED
    DROPPED_ITEM
    EGG
    ELDER_GUARDIAN
    ENDER_CRYSTAL
    ENDER_DRAGON
    ENDER_PEARL
    ENDER_SIGNAL
    ENDERMAN
    ENDERMITE
    EVOKER
    EVOKER_FANGS
    EXPERIENCE_ORB
    FALLING_BLOCK
    FIREBALL
    FIREWORK
    FISHING_HOOK
    FOX
    GHAST
    GIANT
    GUARDIAN
    HOGLIN
    HORSE
    HUSK
    ILLUSIONER
    IRON_GOLEM
    ITEM_FRAME
    LLAMA
    LLAMA_SPIT
    LEASH_HITCH
    MAGMA_CUBE
    MINECART
    MINECART_CHEST
    MINECART_COMMAND
    MINECART_FURNACE
    MINECART_HOPPER
    MINECART_MOB_SPAWNER
    MINECART_TNT
    MODDED_MISC
    MODDED_LIVING
    MULE
    MUSHROOM_COW
    OCELOT
    PAINTING
    PANDA
    PARROT
    PHANTOM
    PIG
    PIG_ZOMBIE
    PIGLIN
    PILLAGER
    PLAYER
    POLAR_BEAR
    PRIMED_TNT
    PUFFERFISH
    RABBIT
    RAVAGER
    SALMON
    SHEEP
    SHULKER
    SHULKER_BULLET
    SILVERFISH
    SKELETON
    SKELETON_HORSE
    SLIME
    SMALL_FIREBALL
    SNOWBALL
    SNOWMAN
    SPECTRAL_ARROW
    SPLASH_POTION
    SQUID
    STRAY
    STRIDER
    THROWN_EXP_BOTTLE
    TIPPED_ARROW
    TRIDENT
    TRADER_LLAMA
    TROPICAL_FISH
    TURTLE
    VEX
    VILLAGER
    VINDICATOR
    WANDERING_TRADER
    WITCH
    WITHER
    WITHER_SKELETON
    WITHER_SKULL
    WOLF
    ZOGLIN
    ZOMBIE
    ZOMBIE_HORSE
    ZOMBIE_VILLAGER
    ZOMBIFIED_PIGLIN
```