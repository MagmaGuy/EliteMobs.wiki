- [What are Custom Events?](#what-are-custom-events-)
- [I don't know what a BOOLEAN/DOUBLE/STRING/STRING LIST are](#i-don-t-know-what-a-boolean-double-string-string-list-are)
  * [Action Events](#action-events)
    + [chance](#chance)
    + [breakableMaterials](#breakablematerials)
  * [Timed Events](#timed-events)
    + [customSpawn](#customspawn)
    + [**localCooldown**](#--localcooldown--)
    + [globalCooldown](#globalcooldown)
    + [weight](#weight)
    + [eventDuration](#eventduration)
    + [endEventWithBossDeath](#endeventwithbossdeath)
    + [eventEndTime](#eventendtime)
    + [minimumPlayerCount](#minimumplayercount)
  * [Shared Event Properties](#shared-event-properties)
    + [isEnabled](#isenabled)
    + [eventType](#eventtype)
    + [bossFileNames](#bossfilenames)
    + [announcementPriority](#announcementpriority)
    + [startMessage](#startmessage)
    + [endMessage](#endmessage)
    + [eventStartCommands](#eventstartcommands)
    + [eventEndCommands](#eventendcommands)
    + [announcementPriority](#announcementpriority-1)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


This guide is for EliteMobs 7.3.4 and later

# What are Custom Events?

Custom Events here refer to events that occur randomly in-game, whether based on player actions or having a timed trigger. The plugin comes preloaded with a number of Custom Events, such as the Balrog event, the Kraken event and the Treasure Goblin events, to name a few.

This system is called **Custom** Events because the events can not only be customized but created. What follows is a guide on how to create and customize your own events.

# I don't know what a BOOLEAN/DOUBLE/STRING/STRING LIST are

[Click here for a full explanation on how to set these values properly! These settings are universal to pretty much all plugins, so it's worth learning.](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Config-files#getting-started)

## Action Events

Action Events are events that happen based on a specific player action. These usually have an extremely low chance to happen, such as 0.01%, and are meant to only be faced by the player creating the event.

Since these are based on player action, the frequency at which they happen is random and highly reliant on how many players are online and if they are doing actions that might lead to these events occurring.

### chance

`chance: DOUBLE` Sets the chance of the event happening every time the other conditions are met. This value should be very low.  As an example, the Balrog has a 0.0001 `chance` to spawn (`1.0E-4` is the same as 0.0001) when mining for any ore. Any more frequent and it would actively be annoying for the more dedicated players. I recommend picking amounts between 0.01 (1 in 100) and 0.0001 (1 in 10,000).

### breakableMaterials

`breakableMaterials: STRING LIST` Sets the list of block types that will count towards the chance roll for `BREAK_BLOCK` event types. In the example above, it will have a chance to happen if players break `COAL_ORE` `IRON_ORE` `GOLD_ORE` `LAPIS_ORE` `DIAMOND_ORE` `EMERALD_ORE` `REDSTONE_ORE` . You can find the list of valid materials [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html). **If you do not use the materials EXACTLY as listed on that page, it will not work.**

## Timed Events

Timed Events are events that happen in a specified time interval. More specifically, they are a list of events that get picked from a list using weighed probability, and then follow customizable cooldown rules before the next Timed Event happens.

To give a simple example, let's say that the Treasure Goblin event has a `weight` of **100**, and let's say that the Dead Moon event has a `weight` of **10**. This means that the Treasure Goblin event will be picked 10x more than the Dead Moon event.

Let's go one step further and say you add a Meteor event to the list of possible events with a `weight` of **10**. This means that the chances of the Dead Moon event and the Meteor event are happening are equal, and that the Treasure Goblin event is 10x more likely to happen than either of the other events.

Using weighted probabilities means you can keep adding events without having to tweak the chances of everything else happening. However, keep in mind that this increases the total weight. If you later add a Troll event with a `weight` of **1000000**, the odds of of you ever seeing a Treasure Goblin event are equal to the total weight of all events vs the weight of the Treasure Goblin's event, or in this case `1000000 + 100 + 10 + 10 : 10` or `1000120 : 10`, which is about 0.001%. **Make sure you try to keep the weights consistent!** If not, you will almost entirely stop seeing certain events, while others will happen all the time.

Finally, there is one important thing to mention and that's event queuing. Certain events, like the Dead Moon, require specific conditions to start. If this event is queued, nothing will happen until the conditions are met. It can happen that the conditions are met a few seconds later, or a few hours later, and this will result in moments where seemingly no events are happening, while in others they seem to be happening back to back. **If you aren't seeing an event happening, instead of just trying to increase the weight, make sure you see what the conditions for it to start are!**

### customSpawn

`customSpawn: String` Sets the custom spawn that the boss will do. This is the most important setting for timed events, as it may set where and when the boss will spawn. The value should be valid [custom spawn](https://github.com/MagmaGuy/EliteMobs/wiki/Creating-Custom-Spawns) configuration file.

### **localCooldown**

`localCooldown: DOUBLE` Sets the amount of time, in minutes, before the next time this event can start again. This starts counting when the event actually starts.

### globalCooldown

`globalCooldown: DOUBLE` Sets the amount of time, in minutes, before any event can start again. This starts counting when the event is queued, not necessarily when it starts. The global cooldown persists through restarts, and is based on real time.

### weight

`weight: DOUBLE` Sets the relative weight of the event compared to other events for event randomization. This is explained above at the start of Creating a Timed Event. By default, frequent events should have a `weight` of 100, rare events should have a `weight` of 10 and extremely rare events should have a `weight` of 1.

### eventDuration

`eventDuration: DOUBLE` Sets the maximum duration of the event. By default, events will end earlier if the primary bosses are killed.

### endEventWithBossDeath

`endEventWithBossDeath: BOOLEAN` Sets whether events should end with boss deaths or should go for the full `eventDuration`. This is true by default. If you want to set it to false, you will have to set a valid `eventDuration` so the event can end.

### eventEndTime

`eventEndTime: INTEGER` Sets the in-game time at which the event will end.

### minimumPlayerCount

`minimumPlayerCount: INTEGER` Sets the minimum amount of online players for this event to trigger.

## Shared Event Properties

The following config fields can be applied to every event type, unless otherwise stated.

### isEnabled

`isEnabled: BOOLEAN` Sets whether this event is enabled. This is where you disable events, as trying to delete defaults will simply cause them to get generated again.

### eventType

`eventType: STRING` Sets how the boss can spawn. Action Events have the following Event Types:

*   `BREAK_BLOCK` Chance to spawn when a block is broken - requires a `chance` and a `breakableMaterials` list
*   `TILL_SOIL` Chance to spawn when a block gets tilled into farmland - requires a `chance`
*   `FISH` Chance to spawn when a player successfully fishes something - requires a `chance`
*   `TIMED_EVENT` Chance to happen based on a configurable time delay - requires a `weight`, `localCooldown` and `globalCooldown`

As you can see, not only is this the most important setting for the Custom Event, but specific Event Types require specific configuration fields to be present in the configuration file. Make sure to include all of the required fields!

### bossFileNames

`bossFileNames: STRING LIST` Sets which bosses spawn when the event conditions are met. Currently, **every Custom Event must spawn at least one Custom Boss for the event to happen.** While further bosses can be spawned through other methods, such as reinforcements, this will set the main bosses to check. 

**For Action Events, the Custom Event starts when the main boss(es) spawn, and ends when they are dead or otherwise gone.**

### announcementPriority

`announcementPriority: INTEGER` Set the Announcement Priority for the messages of the event. More info about this can be found [here](https://github.com/MagmaGuy/EliteMobs/wiki/Announcement-Priority-System).

### startMessage

`startMessage: STRING` Sets the message to be sent when the event starts. **Note**: Whenever possible use the Custom Boss' spawn message instead, as it allows you to do far more things.

### endMessage

`endMessage: STRING` Sets the message to be sent when the event ends. **Note**: Whenever possible use the Custom Boss' spawn message instead, as it allows you to do far more things.

### eventStartCommands

`eventStartCommands: STRING LIST` Sets the list of commands that will run when the event starts.

### eventEndCommands

`eventEndCommands : STRING LIST` Sets the list of commands that will run when the event ends.

### announcementPriority

`announcementPriority: INTEGER` Sets the [announcement priority](https://github.com/MagmaGuy/EliteMobs/wiki/Announcement-Priority-System) of the event.