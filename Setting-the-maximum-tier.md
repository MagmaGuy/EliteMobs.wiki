**Setting the maximum tier is the most important part of setting up EliteMobs. Please do it right.**

# What is a tier?

Tiers are how items are measured in terms of power. The formula for this is material worth + main enchantment level. Here's a few examples:
* A diamond helmet with protection 5 has a material value of 1 and a main enchantment at level 5, hence `1+5=6` it is tier 6
* A wooden sword with no enchantments has a material value of 0 and a main enchantment at level 0, hence `0+0=0` it is tier 0
* An iron sword with sharpness 99 has a material value of 0.66 and a main enchantment at level 99, hence `0.66+99=99.66` it is tier 99.66

# What does setting the maximum tier do?

By setting the maximum tier you set the maximum level for sharpness/protection/power (and secondary) enchantments, meaning that if you set it to 100 you are allowing players to progress to a maximum enchantment level of 99

# **Does this break minecraft / pvp / other plugins?**

**No.**

EliteMobs doesn't spawn enchantments with a level over 5. What it does is write custom lore to trick players into thinking an item has really high enchantment levels, while hiding the real enchantments.

## Does this mean that enchantment levels are meaningless?

**Absolutely not.** EliteMobs has a custom combat system. For EliteMobs, those fake enchantments are as real as real enchantments. It's just that outside of EliteMobs they are always just level 5 at best.

# How do I set the maximum tier level?

This should be done from in-game or on console through the command `/elitemobs setmaxtier [tierLevel]`. **I highly recommend you set it to 100, as low tier levels will not be able to experience a lot of the advanced mechanics EliteMobs has to offer.** Hence, the command should be `/elitemobs setmaxtier 100`.