# Dragonfire

[← traits](README.md)

## Dragonfire

id `520169` · JP 竜炎 · internal 龙炎

At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

> At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attack reduction trigger*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `520169004`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520169003` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): -18 Damage Bonus*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -1800 |

  <details><summary>raw data</summary>

  element `520169004` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 3, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-1800\|2#0`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Exclusive skill damage increased by 60%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 5400 |

  <details><summary>raw data</summary>

  element `520169002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#5400\|2#0`

  </details>

## Kibo with this trait

- [Drablaze](../kibo/Drablaze.md) — fixed trait
- [Draforg](../kibo/Draforg.md) — fixed trait
- [Draphy](../kibo/Draphy.md) — fixed trait
- [Seaclid](../kibo/Seaclid.md) — fixed trait
