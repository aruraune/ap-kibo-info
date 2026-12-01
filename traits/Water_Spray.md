# Water Spray

[← traits](README.md)

## Water Spray

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101308` · JP 飛び散る水しぶき · internal 水花四溅

After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

> After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wet weather — After using a special skill, the whole team's Water-type damage increases by 2%, up to a maximum of 20%.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510130802`: **WATER_SHOOTDMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): All-team water attribute damage increased by 2%, up to a maximum of 20%*
  - then applies element `510130802`: **WATER_SHOOTDMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): All-team water attribute damage increased by 2%, up to a maximum of 20%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510130801` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **WATER_SHOOTDMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): All-team water attribute damage increased by 2%, up to a maximum of 20%*

  duration: -1 (as stored) · amount: 290

  <details><summary>raw data</summary>

  element `510130802` (ConfigTChangePropertyElementParams) · maxCount -1, time -1, combineType Overlying, combineNumber 10, attributeID WATER_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#290\|2#0`

  </details>

## Kibo with this trait

- [Bluda](../kibo/Bluda.md) — fixed trait
- [Blue Signa](../kibo/Blue_Signa.md) — fixed trait
- [Kaea](../kibo/Kaea.md) — fixed trait
