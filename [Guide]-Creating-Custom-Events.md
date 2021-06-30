This guide is for EliteMobs 7.3.4 and later

# What are Custom Events?

Custom Events here refer to events that occur randomly in-game, whether based on player actions or having a timed trigger. The plugin comes preloaded with a number of Custom Events, such as the Balrog event, the Kraken event and the Treasure Goblin events, to name a few.

This system is called **Custom** Events because the events can not only be customized but created. What follows is a guide on how to create and customize your own events.

## Creating an Action Event

Action Events are events that happen based on a specific player action. These usually have an extremely low chance to happen, such as 0.01%, and are meant to only be faced by the player creating the event.

Since these are based on player action, the frequency at which they happen is random and highly reliant on how many players are online and if they are doing actions that might lead to these events occurring.

### Sample Custom Action Event

```yaml
isEnabled: true
eventType: BREAK_BLOCK
bossFilenames:
- balrog.yml
chance: 1.0E-4
breakableMaterials:
- COAL_ORE
- IRON_ORE
- GOLD_ORE
- LAPIS_ORE
- DIAMOND_ORE
- EMERALD_ORE
- REDSTONE_ORE
```

Let's break this down.

### isEnabled

`isEnabled = true` Sets whether this event is enabled. This is where you disable events, as trying to delete defaults will simply cause them to get generated again.

### EventType

`eventType: BREAK_BLOCK` Sets how the boss can spawn. Action Events have the following Event Types:

*   `BREAK_BLOCK` Chance to spawn when a block is broken - requires a `chance` and a `breakableMaterials` list
*   `TILL_SOIL` Chance to spawn when a block gets tilled into farmland - requires a `chance`
*   `FISH` Chance to spawn when a player successfully fishes something - requires a `chance`

As you can see, not only is this the most important setting for the Custom Event, but specific Event Types require specific configuration fields to be present in the configuration file. Make sure to include all of the required fields!

### bossFileNames

`bossFileNames` Sets which bosses spawn when the event conditions are met. Currently, **every Custom Event must spawn at least one Custom Boss for the event to happen.** While further bosses can be spawned through other methods, such as reinforcements, this will set the main bosses to check. 

**For Action Events, the Custom Event starts when the main boss(es) spawn, and ends when they are dead or otherwise gone.**

### chance

`chance` Sets the chance of the event happening every time the other conditions are met. This value should be very low.  As an example, the Balrog has a 0.0001 `chance` to spawn (`1.0E-4` is the same as 0.0001) when mining for any ore. Any more frequent and it would actively be annoying for the more dedicated players. I recommend picking amounts between 0.01 (1 in 100) and 0.0001 (1 in 10,000).

### breakableMaterials

`breakableMaterials` Sets the list of block types that will count towards the chance roll for `BREAK_BLOCK` event types. In the example above, it will have a chance to happen if players break `COAL_ORE` `IRON_ORE` `GOLD_ORE` `LAPIS_ORE` `DIAMOND_ORE` `EMERALD_ORE` `REDSTONE_ORE` . You can find the list of valid materials [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html). **If you do not use the materials EXACTLY as listed on that page, it will not work.**

### announcementPriority

`announcementPriority` Set the Announcement Priority for the messages of the event. More info about this can be found [here](https://github.com/MagmaGuy/EliteMobs/wiki/Announcement-Priority-System).

### startMessage

`startMessage` Sets the message to be sent when the event starts. **Note**: Whenever possible use the Custom Boss' spawn message instead, as it allows you to do far more things.

### endMessage

`endMessage` Sets the message to be sent when the event ends. **Note**: Whenever possible use the Custom Boss' spawn message instead, as it allows you to do far more things.

### eventStartCommands

`eventStartCommands` Sets the list of commands that will run when the event starts.

### eventEndCommands

`eventEndCommands` Sets the list of commands that will run when the event ends.

## Creating a Timed Event

Coming soon thanks to Patreon and hilarious amounts of caffeine! Name a more iconic duo, I'll wait.