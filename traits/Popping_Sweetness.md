# Popping Sweetness

[← traits](README.md)

## Popping Sweetness

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `520201` · JP 弾ける甘さ · internal 弹跳甜心

Each time its Kibo Special Skill deals DMG, increases this Kibo's ATK by 0.8% for 16s. Max 20 stacks.

> Each time its Kibo Special Skill deals DMG, increases this Kibo's ATK by 0.8% for 16s. Max 20 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight Convergence - Trigger 1 — Trigger before ultimate*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `520201004`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Starlight Convergence - effect*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `520201001` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Starlight Convergence - effect*

  duration: 16 s · amount: 0.8%

  <details><summary>raw data</summary>

  element `520201004` (ConfigTChangePropertyElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 20, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#80\|2#0`

  </details>

## Kibo with this trait

- [Downybrinny](../kibo/Downybrinny.md) — fixed trait
