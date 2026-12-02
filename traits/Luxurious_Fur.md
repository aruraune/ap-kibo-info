# Luxurious Fur

[← traits](README.md)

## Luxurious Fur

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101111` · JP 豪奢な毛皮 · internal 华贵皮毛

Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

> Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Luxurious Fur — Unaffected by abnormal status; after casting a special skill, whole team's crit damage and overlimit crit increased by 15%, lasting 15s*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510111102`: **CRI_DMG flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Crit Damage increased by 15%*
  - then applies element `510111103`: **MASTERY_INC flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): 🇰Overlimit crit increased by 15%*
  - then applies element `510111102`: **CRI_DMG flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Crit Damage increased by 15%*
  - then applies element `510111103`: **MASTERY_INC flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): 🇰Overlimit crit increased by 15%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510111101` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit Damage increased by 15%*

  duration: 15 s · amount: 650

  <details><summary>raw data</summary>

  element `510111102` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#650\|2#0`

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 🇰Overlimit crit increased by 15%*

  duration: 15 s · amount: 650

  <details><summary>raw data</summary>

  element `510111103` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#650\|2#0`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Unaffected by abnormal status — Control immunity*

  duration: -0.001 s

  <details><summary>raw data</summary>

  element `510111104` (ConfigTImmuneElementParams) · maxCount -1, combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

## Kibo with this trait

- [Corovulpe](../kibo/Corovulpe.md) — fixed trait
- [Floratail](../kibo/Floratail.md) — fixed trait
- [Leafox](../kibo/Leafox.md) — fixed trait
- [Reidos](../kibo/Reidos.md) — fixed trait
