# Charge Crystal

[← traits](README.md)

## Charge Crystal

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101304` · JP チャージ結晶 · internal 蓄能结晶

Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

> Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charging Crystal — Each time a Kibo skill is used, increase Overlimit Intensity by 2.5%, up to a maximum of 25%.*
  - condition 11 with param 13
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510130402`: **MASTERY +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Increases ultra-limit crit strength by 2.5%, up to a maximum of 25%*
  - then applies element `510130402`: **MASTERY +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Increases ultra-limit crit strength by 2.5%, up to a maximum of 25%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510130401` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **MASTERY +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Increases ultra-limit crit strength by 2.5%, up to a maximum of 25%*

  duration: 30 s · amount: 1.3%

  <details><summary>raw data</summary>

  element `510130402` (ConfigTChangePropertyElementParams) · maxCount -1, time 30000, combineType Overlying, combineNumber 10, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#130\|2#0`

  </details>

## Kibo with this trait

- [Cobaltag](../kibo/Cobaltag.md) — fixed trait
- [Crimzol](../kibo/Crimzol.md) — fixed trait
- [Rubeetle](../kibo/Rubeetle.md) — fixed trait
- [Rubitz](../kibo/Rubitz.md) — fixed trait
- [Sapitz](../kibo/Sapitz.md) — fixed trait
- [Sapphiras](../kibo/Sapphiras.md) — fixed trait
