Universal loot format. Used by EliteMobs in several different locations.

Please note that this is the latest format and the one that is recommended to use, but some alternative formats exist.

<div align="center">

General settings:

| Key | Details | Values | Default |
|-|:-:|-|-|
| `chance` | Sets the chance of the loot dropping. | Double | `1.0` |
| `amount` | Sets the amount of this loot entry to drop | Integer | `1` |
| `ignorePlayerLevel` | Makes the loot drop ignore the player loot limiter | Boolean  | `false` |

Dropping elite items:
| Key | Details | Values | Default |
|-|:-:|-|-|
| `filename` | Sets the file name of the Custom Item to use. | Filename | none |

Dropping elite coins:
| Key | Details | Values | Default |
|-|:-:|-|-|
| `currencyAmount` | Sets the amount of coins that will be dropped. | Integer | none |

Dropping vanilla items:
| Key | Details | Values | Default |
|-|:-:|-|-|
| `material` | Sets the material of the item dropped. | Material | none |

Arenas:
| Key | Details | Values | Default |
|-|:-:|-|-|
| `wave` | Sets the wave at which this loot entry will drop. Only for use in arenas. | Integer | none |
| `level` | Sets the level of the loot drop. Only for use in arenas. | Integer | none |

Instanced dungeons:
| Key | Details | Values | Default |
|-|:-:|-|-|
| `difficultyID` | Sets the list of instanced dungeon difficulties this loot will drop for. Only for use in instanced dungeons. | String | none |

</div>