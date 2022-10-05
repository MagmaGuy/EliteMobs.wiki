# Events

EliteScripts are event-based. This means that they are launched when a specific event is triggered. The following are the currently valid events:
| Event | Details | Direct Target |
|--------------|:-----:|:-----------:|
| EliteMobDamagedByEliteMobEvent | Elite damaged by another elite | ❌ |
| EliteMobDamagedByPlayerEvent | Elite damaged by a player | ✅ |
| EliteMobDamagedEvent | Elite damaged by anything | ❌ |
| EliteMobDeathEvent | Elite death | ❌ |
| EliteMobEnterCombatEvent | Elite enter combat with player | ✅ |
| EliteMobExitCombatEvent | Elite exit combat | ❌ |
| EliteMobHealEvent | Elite full heal | ❌  |
| EliteMobSpawnEvent | Elite spawn | ❌ |
| EliteMobTargetPlayerEvent| Elite target player | ✅ |
| PlayerDamagedByEliteMobEvent| Elite damage player | ✅ |
| ElitePhaseSwitchEvent | Boss spawn from phase switch | ❌ |

**Note: "Elite" refers to any aggressive entity spawned by the plugin, no matter if they're a reinforcement, a boss or anything else.**

`Direct Target` is used by the Script Targets, more on that [here](https://github.com/MagmaGuy/EliteMobs/wiki/Elite-Script-Targets#targets).
