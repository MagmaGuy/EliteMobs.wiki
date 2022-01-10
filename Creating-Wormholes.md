As of EliteMobs 7.3.12-SNAPHSHOT-8 EliteMobs has wormholes.

# What are Wormholes?

Wormholes are a kind of highly efficient portal-to-portal teleportation system. The portals are marked with visual effects.

# Wormhole mechanics

Wormholes can do the following:

*   Go through one portal to reach the destination portal, and go from the destination portal back to the first one.
*   Play a sound when players go through them
*   Temporarily blind players while going through them to smooth the transition
*   Push players out to avoid getting caught in a teleport loop
*   Lock players out of teleporation for 5 seconds to avoid getting caught in a teleport loop
*   Play elaborate visual effects
*   Require permissions to use the wormhole
*   Require the use of currency to use the wormhole
*   Notify players and admins when the destination portal is not available

# Creating a Wormhole

Wormholes are added as configuration files to the wormholes folder. It is possible to create subfolders, and it is recommended to do so if you are adding wormholes for specific dungeons, under the format \` ~/plugins/EliteMobs/wormholes/dungeonName/dungeonName\_identifier.yml\`.

The following is an example of a valid Wormhole config:

```yaml
isEnabled: true
location1: em_primis,1288.5,19,452.5,135,-23
location2: em_primis,1288.5,-39,451.5,180,-1
```

### Mandatory config fields

#### isEnabled

`isEnabled: true` sets whether the wormhole is enabled.

#### location1

`location1: worldName,x,y,z,pitch,yaw` sets the first location of the wormhole with the standard configuration file fomat `worldName,x,y,z,pitch,yaw` .

#### location2

`location2: worldName,x,y,z,pitch,yaw` sets the second location of the wormhole, same way \`location1\` works.

### Optional config fields

#### type

`type: CRYSTAL` sets the visual effect type of the portal. Current valid values are: `NONE`, `CUBE`, `CRYSTAL`. Defaults to `CUBE`

#### blindPlayer

`blindPlayer: true` sets whether the player will get a temporarily blindness effect to smooth the teleport transition. Defaults to `false`.

#### permission

`permission: your.permission` sets the permission required to use the portal. No default value.

#### coinCost

`coinCost: 10` sets the cost of using the portal. No default value.

#### particleColor

`particleColor: 0x800080` sets the color of the particles of the portal. Uses hexadecimal color codes, with the format `0x` followed by the hexcode. [You can preview hex codes here](https://www.w3schools.com/colors/colors_hexadecimal.asp), just remove the `#`.

#### location1Text

`location1Text: "&cMy text here"` sets the text to be displayed above the wormhole at location 1. Accepts the traditional Minecraft color codes for coloring.

#### location2Text

`location2Text: "&2My text here"` sets the text to be displayed above the wormhole at location 2. Same as `location1Text`.