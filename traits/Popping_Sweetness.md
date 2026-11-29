# Popping Sweetness

[← traits](README.md)

## Popping Sweetness

id `520201` · JP 弾ける甘さ · internal 弹跳甜心

Each time its Kibo Special Skill deals DMG, increases this Kibo's ATK by 0.8% for 16s. Max 20 stacks.

> Each time its Kibo Special Skill deals DMG, increases this Kibo's ATK by 0.8% for 16s. Max 20 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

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
