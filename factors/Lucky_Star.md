# Lucky Star

[← factors](README.md)

JP ラッキースター · id `533813` · rarity 6 · type Damage Boost

## Lucky Star

id `533813` · JP ラッキースター · internal 幸运星

When this Kibo uses its Kibo Special Skill, has a 100% chance to increase its EX Power by 59 for 10s.

> When this Kibo uses its Kibo Special Skill, has a 100% chance to increase its EX Power by 59 for 10s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): When casting a special skill, 10% chance to increase Tuning Intensity by 10% for 10s*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → always passes (Z = 0)
  - then applies element `533813002`

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `533813001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Increase tuning intensity by 10% for 10s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 10% |

  <details><summary>raw data</summary>

  element `533813002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0`

  </details>

