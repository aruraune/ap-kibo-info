# Holy Punishment

[← traits](README.md)

## Holy Punishment

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `520171` · JP 聖なる懲戒 · internal 神圣惩戒

Enemies hit by its Kibo Special Skill take 1.4% more Light DMG for 24s. Max 10 stacks.

> Enemies hit by its Kibo Special Skill take 1.4% more Light DMG for 24s. Max 10 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Divine Retribution — Reduce Light resistance of enemies hit by Exclusive Skill by 4.3%, stacks up to 10 times, lasts 5s*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `520171002`: **LIGHT_DEFENSE flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Reduce light resistance of enemies hit by exclusive skill by 4.3%, stacks up to 10 times, lasts 5s,*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520171001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **LIGHT_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Reduce light resistance of enemies hit by exclusive skill by 4.3%, stacks up to 10 times, lasts 5s,*

  duration: 24 s · amount: -140

  <details><summary>raw data</summary>

  element `520171002` (ConfigTChangePropertyElementParams) · maxCount -1, time 24000, combineType Overlying, combineNumber 10, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-140\|2#0`

  </details>

## Kibo with this trait

- [Royle](../kibo/Royle.md) — fixed trait
