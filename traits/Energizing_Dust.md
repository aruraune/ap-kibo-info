# Energizing Dust

[← traits](README.md)

## Energizing Dust

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101601` · JP 活性燐粉 · internal 活性磷粉

After using a Kibo Special Skill, increases ATK for this Kibo and partner by 1.7% for 30s. Max 6 stacks.

> After using a Kibo Special Skill, increases ATK for this Kibo and partner by 1.7% for 30s. Max 6 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Active Phosphor Powder — After casting a skill, Kibo and partner character ATK increases by 2%, stacking up to 6 times, lasting 30s.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510160102`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Kibo and partner character attack increased by 2%, stacks up to 6 times, lasts 30s.*
  - then applies element `510160102`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Kibo and partner character attack increased by 2%, stacks up to 6 times, lasts 30s.*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510160101` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Kibo and partner character attack increased by 2%, stacks up to 6 times, lasts 30s.*

  duration: 30 s · amount: 1.7%

  <details><summary>raw data</summary>

  element `510160102` (ConfigTChangePropertyElementParams) · maxCount -1, time 30000, combineType Overlying, combineNumber 6, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#170\|2#0`

  </details>

## Kibo with this trait

- [Halcy](../kibo/Halcy.md) — fixed trait
- [Halu](../kibo/Halu.md) — fixed trait
- [Lepidelic](../kibo/Lepidelic.md) — fixed trait
- [Phantomfly](../kibo/Phantomfly.md) — fixed trait
