# Fear

[← factors](README.md)

JP 恐怖 · id `531123` · rarity 2 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## Fear

id `531123` · JP 恐怖 · internal 恐惧

Reduces this Kibo's ATK by 1.5%.

> Reduces this Kibo's ATK by 1.5%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Factor effect - Unconditional - ATK% - X — Light Red*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -1.5% |

  <details><summary>raw data</summary>

  element `53112301` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-150\|2#0\|7#10000`

  </details>

