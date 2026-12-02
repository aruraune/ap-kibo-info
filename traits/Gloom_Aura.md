# Gloom Aura

[← traits](README.md)

## Gloom Aura

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101312` · JP 幽闇のオーラ · internal 幽暗氛围

After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

> After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dark Matter — After using a special skill, self and partner gain minor Dark damage boost.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510131202`: **DARK_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Self and partner gain 10% Dark damage boost for 15s.*
  - then applies element `510131202`: **DARK_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Self and partner gain 10% Dark damage boost for 15s.*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510131201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **DARK_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Self and partner gain 10% Dark damage boost for 15s.*

  duration: 15 s · amount: 1400

  <details><summary>raw data</summary>

  element `510131202` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Cover, attributeID DARK_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

## Kibo with this trait

- [Big Chalky & Inky](../kibo/Big_Chalky__Inky.md) — fixed trait
- [Gururu](../kibo/Gururu.md) — fixed trait
- [Lan Xiangzi](../kibo/Lan_Xiangzi.md) — fixed trait
- [Nebula Eon](../kibo/Nebula_Eon.md) — fixed trait
