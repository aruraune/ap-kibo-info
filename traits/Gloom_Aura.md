# Gloom Aura

[← traits](README.md)

## Gloom Aura

id `5101312` · JP 幽闇のオーラ · internal 幽暗氛围

After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

> After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dark Matter — After using a special skill, self and partner gain minor Dark damage boost.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510131202`
  - then applies element `510131202`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510131201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **DARK_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Self and partner gain 10% Dark damage boost for 15s.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 1400 |

  <details><summary>raw data</summary>

  element `510131202` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID DARK_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

## Kibo with this trait

- [Big Chalky & Inky](../kibo/Big_Chalky__Inky.md) — fixed trait
- [Gururu](../kibo/Gururu.md) — fixed trait
- [Lan Xiangzi](../kibo/Lan_Xiangzi.md) — fixed trait
- [Nebulion](../kibo/Nebulion.md) — fixed trait
