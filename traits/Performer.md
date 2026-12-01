# Performer

[← traits](README.md)

## Performer

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101313` · JP 演奏家 · internal 演奏家

After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

> After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Performer — After using a special skill, all units on the field gain a small attack increase and a small defense decrease for 15s.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510131302`: **ATK +%** · re-apply: coexist (共存) — *Developer note (machine-translated): Allied units gain ATK increased by 10%*
  - then applies element `510131302`: **ATK +%** · re-apply: coexist (共存) — *Developer note (machine-translated): Allied units gain ATK increased by 10%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510131301` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Allied units gain ATK increased by 10%*

  duration: 24 s · amount: 2%

  <details><summary>raw data</summary>

  element `510131302` (ConfigTChangePropertyElementParams) · maxCount -1, time 24000, combineType Coexist, combineNumber 2, attributeID ATK, calculateType Percentage, checkType Away, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#200\|2#0`

  </details>

- `510131303`: no config asset
## Kibo with this trait

- [Frogremi](../kibo/Frogremi.md) — fixed trait
- [Frogure](../kibo/Frogure.md) — fixed trait
- [Notepole](../kibo/Notepole.md) — fixed trait
