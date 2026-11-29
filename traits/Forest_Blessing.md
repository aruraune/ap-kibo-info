# Forest Blessing

[← traits](README.md)

## Forest Blessing

id `5101307` · JP 森の祝福 · internal 森林祝福

Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

> Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Forest Blessing — When gaining a Wood attribute mark, all Wood attribute units on the team gain 3% Overlimit Crit for 20s.*
  - condition 13 with param 550
  - then applies element `510130702`
  - then applies element `510130702`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510130701` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All Wood-attribute units in the team gain 7% overlimit crit for 20s.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 20 s | 700 |

  <details><summary>raw data</summary>

  element `510130702` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

## Kibo with this trait

- [Browdy](../kibo/Browdy.md) — fixed trait
- [Foundy](../kibo/Foundy.md) — fixed trait
- [Kinoka](../kibo/Kinoka.md) — fixed trait
