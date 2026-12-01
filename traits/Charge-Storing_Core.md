# Charge-Storing Core

[← traits](README.md)

## Charge-Storing Core

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101516` · JP 蓄電する芯 · internal 蓄变电芯

After using a Kibo Special Skill, increases Lightning allies' CRIT DMG by 22% for 16s.

> After using a Kibo Special Skill, increases Lightning allies' CRIT DMG by 22% for 16s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): After casting a special skill, all Electric-attribute allies in the team gain +15% crit damage for 16s;*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510151602`: **CRI_DMG flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): All Electric-attribute allies' Crit DMG increased by 15%*
  - then applies element `510151602`: **CRI_DMG flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): All Electric-attribute allies' Crit DMG increased by 15%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510151603` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All Electric-attribute allies' Crit DMG increased by 15%*

  duration: 16 s · amount: 2200

  <details><summary>raw data</summary>

  element `510151602` (ConfigTChangePropertyElementParams) · maxCount -1, time 16000, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2200\|2#0`

  </details>

## Kibo with this trait

- [Larappo](../kibo/Larappo.md) — fixed trait
- [Larati](../kibo/Larati.md) — fixed trait
