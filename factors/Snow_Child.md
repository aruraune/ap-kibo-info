# Snow Child

[← factors](README.md)

JP 雪の子 · id `536014` · rarity 5 · type Target Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Snow Child

id `536014` · JP 雪の子 · internal 恋雪

When a Kibo Special Skill hits an enemy, increases that enemy's Ice DMG Taken by 20% for 16s.

> When a Kibo Special Skill hits an enemy, increases that enemy's Ice DMG Taken by 20% for 16s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Elemental Condensation: Ice — Skill damage applies Ice Element Resistance -50% to target*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `536014002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `536014001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ICE_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Skill damage applies Ice Element Resistance -50% to target*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -5000 |

  <details><summary>raw data</summary>

  element `536014002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-5000\|2#0`

  </details>

