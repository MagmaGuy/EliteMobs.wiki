# For all Elite Mobs

You can find this option on MobCombatSettings.yml.

```
commandsOnEliteMobDeath:
- broadcast $players has killed $name! That was level $level!
```

If Player1, Player2 and Player3 all damaged the boss before killing it, this is what the command output will be from console:

```
broadcast Player1 has killed CustomBossName! That was level X!
broadcast Player2 has killed CustomBossName! That was level X!
broadcast Player3 has killed CustomBossName! That was level X!
```

The main goal of this command is not to broadcast messages, but to allow admins to give specific non-elitemobs rewards to players for killing Elite Mobs.

***

# For a specific Custom Boss


[Information available here.](https://github.com/MagmaGuy/EliteMobs/wiki/%5BGuide%5D-Creating-Custom-Bosses#ondeathcommands)