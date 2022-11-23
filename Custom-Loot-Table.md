Universal loot format. Used by EliteMobs in several different locations.

Please note that this is the latest format and the one that is recommended to use, but some alternative formats exist.

<div align="center">

| Key | Details | Values | Default |
|-|:-:|-|-|
| `filename` | Sets the file name of the Custom Item to use. | Filename | none |
| `chance` | Sets the chance of the loot dropping. | Double | `1.0` |
| `amount` | Sets the amount of this loot entry to drop | Integer | 1 |
| `wave` | Sets the wave at which this loot entry will drop. Only for use in arenas. | Integer | none |
| `level` | Sets the level of the loot drop. Only for use in arenas. | Integer | none |
| `ignorePlayerLevel` | Makes the loot drop ignore the player loot limiter | Boolean  | `false` |
| `difficultyID` | Sets the list of instanced dungeon difficulties this loot will drop for. Only for use in instanced dungeons. | String | none |

</div>