# Spinning Wheels

[← factors](README.md)

JP 空回り · id `531067` · rarity 2 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## Spinning Wheels

id `531067` · JP 空回り · internal 用力过猛

After using a Kibo Special Skill, reduces ATK by 1.5% for 8s.

> After using a Kibo Special Skill, reduces ATK by 1.5% for 8s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Factor Effect - Ultimate - ATK% +X — Light Red*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | -1.5% |

  <details><summary>raw data</summary>

  element `53106702` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-150\|2#0\|7#10000`

  </details>

