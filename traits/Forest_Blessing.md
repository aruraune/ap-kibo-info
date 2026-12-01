# Forest Blessing

[← traits](README.md)

## Forest Blessing

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101307` · JP 森の祝福 · internal 森林祝福

Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

> Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Forest Blessing — When gaining a Wood attribute mark, all Wood attribute units on the team gain 3% Overlimit Crit for 20s.*
  - condition 13 with param 550
  - then applies element `510130702`: **MASTERY_INC flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): All Wood-attribute units in the team gain 7% overlimit crit for 20s.*
  - then applies element `510130702`: **MASTERY_INC flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): All Wood-attribute units in the team gain 7% overlimit crit for 20s.*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510130701` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All Wood-attribute units in the team gain 7% overlimit crit for 20s.*

  duration: 20 s · amount: 700

  <details><summary>raw data</summary>

  element `510130702` (ConfigTChangePropertyElementParams) · maxCount -1, time 20000, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#700\|2#0`

  </details>

## Kibo with this trait

- [Browdy](../kibo/Browdy.md) — fixed trait
- [Foundy](../kibo/Foundy.md) — fixed trait
- [Kinoka](../kibo/Kinoka.md) — fixed trait
