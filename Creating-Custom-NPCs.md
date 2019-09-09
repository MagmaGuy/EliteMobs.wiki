As of 7.0.0 creating you own NPC is supported. What follows is a guide on how to create these manually. A webapp to create them  will be made available soon.

# Example NPC

Firstly, you need to know where to find the NPCs. All EliteMobs NPCs are in the ~/EliteMobs/npcs folder (where ~ is whatever your plugin directory is).

Each NPC is stored as its own file, meaning that if you want to create an NPC you'll need to create a new file and upload it to this directory. I recommend you following the naming format (meaning names_are_lowercase_and_separated_with_underscores.yml).

Here we'll be going over a theoretical EliteMobs NPC to show how you can create your own.

```yml
isEnabled: true
name: Example
role: <Example Role>
profession: NITWIT
location: EliteMobs_adventurers_guild,285.5,91,209.5,0,0
greetings:
- I'm a test npc!
farewell:
- Bye!
dialog:
- Test dialog!
canMove: false
canTalk: true
activationRadius: 3.0
canSleep: true
interactionType: CHAT
```

# isEnabled

`isEnabled` sets whether your NPC is enabled or not. Use it to disable default NPCs or NPCs you don't want permanently gone.

# name

`name` sets the display name of the NPC. This is the Minecraft name above the NPC.

# role

`role` sets the role name above the NPC. This is a custom sub-name for NPCs, and is purely visual. It should be used to let players know what your NPC does.

# profession

`profession` sets the profession of the NPC. This is the vanilla profession, and will change the skin that the NPC has. Profession names must be taken from the API [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Villager.Profession.html) or it will default to NITWIT and throw a warning on console.

# location

`location` sets the location of the NPC. Keep in mind that locations can be changed from in-game using `/em npc set [npcFilename]`. The correct format, should you apply it manually, is `worldName,x,y,z,pitch,yaw`.

# greetings

`greetings` sets the list of messages that the NPC can give when a player approaches it.

# farewell

`farewell` sets the list of messages that the NPC can give when a player closes its interaction menu. This is not applicable for some interaction types.

# dialog

`dialog` sets the list of messages that the NPCs can give while a player is near them. It is recommended that you make these message tips about features in your server or in EliteMobs.

# canMove

`canMove` sets whether the NPC will stand where it is or be allowed to roam. Please note that roaming is not fully supported at this time and cause annoying issues.

# canTalk

`canTalk` sets whether the NPC is able to say greeting, farewell and dialog messages.

# activationRadius

`activationRadius` sets the radius, in blocks, within which the NPC will use their dialog with players. It is not recommended to go above 3, as large numbers may start causing TPS drops.

# canSleep

`canSleep` sets whether an NPC can sleep. When enabled, the NPCs will disappear during night time, leaving a message where they were standing saying they are sleeping. They go away at sunset and come back at dawn.

# interactionType

`interactionType` sets the type of interaction the NPC will have. The following are valid interaction types:

## GUILD_GREETER

Used for setting the guild difficulty

## CHAT

Used for chat. Right clicking an NPC with this setting will output the chat they have on the `dialog` field.

## CUSTOM_SHOP

Used to open the custom items shop menu.

## PROCEDURALLY_GENERATED_SHOP

Used to open the procedurally generated items shop menu

## QUEST_GIVER

Used to open the main quest menu.