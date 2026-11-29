# Blazing Sun

[← factors](README.md)

JP 烈日 · id `536020` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Blazing Sun

id `536020` · JP 烈日 · internal 炽阳

Increases all allies' Fire DMG by 5%, and increases their CRIT Rate and ATK by 5% each. Does not stack.

> Increases all allies' Fire DMG by 5%, and increases their CRIT Rate and ATK by 5% each. Does not stack.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **FIRE_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Disenchant — Team Fire Element Damage increased by 6*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `536020001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0`

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Disenchant — Team Crit increased by 6%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `538038002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Disenchant — Team ATK increased by 6%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 5% |

  <details><summary>raw data</summary>

  element `538038003` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- `536020002`: no config asset
- `536020003`: no config asset
## Kibo that list it

- [Bluebloom Kit](../kibo/Bluebloom_Kit.md) — innate factor pool
- [Dreambloom Nine-Tail](../kibo/Dreambloom_Nine-Tail.md) — innate factor pool
- [Silkbloom Spiritfox](../kibo/Silkbloom_Spiritfox.md) — innate factor pool
