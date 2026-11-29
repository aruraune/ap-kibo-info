# Fear

[← factors](README.md)

JP 恐怖 · id `531123` · rarity 2 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## Fear

id `531123` · JP 恐怖 · internal 恐惧

Reduces this Kibo's ATK by 1.5%.

> Reduces this Kibo's ATK by 1.5%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Factor effect - Unconditional - ATK% - X — Light Red*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -1.5% |

  <details><summary>raw data</summary>

  element `53112301` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-150\|2#0\|7#10000`

  </details>

