# Trickster

[← factors](README.md)

JP 曲者 · id `536003` · rarity 5 · type Target Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Trickster

id `536003` · JP 曲者 · internal 狡黠如风

When this Kibo deals DMG, has a 5% chance to reduce enemy DEF by 17% for 10s.

> When this Kibo deals DMG, has a 5% chance to reduce enemy DEF by 17% for 10s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Nourish — When dealing damage, 5% chance to apply Defense Down to the target;*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>9500,1,0)`
  - then applies element `536003002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `536003001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Defense decreases by 10%, lasts 10s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -17% |

  <details><summary>raw data</summary>

  element `536003002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1700\|2#0`

  </details>

