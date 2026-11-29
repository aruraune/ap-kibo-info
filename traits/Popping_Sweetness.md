# Popping Sweetness

[← traits](README.md)

## Popping Sweetness

id `520201` · JP 弾ける甘さ · internal 弹跳甜心

Each time its Kibo Special Skill deals DMG, increases this Kibo's ATK by 0.8% for 16s. Max 20 stacks.

> Each time its Kibo Special Skill deals DMG, increases this Kibo's ATK by 0.8% for 16s. Max 20 stacks.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Starlight Convergence - Trigger 1 — Trigger before ultimate*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `520201004`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `520201001` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Starlight Convergence - effect*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 0.8% |

  <details><summary>raw data</summary>

  element `520201004` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 20, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#80\|2#0`

  </details>

## Kibo with this trait

- [Downybrinny](../kibo/Downybrinny.md) — fixed trait
