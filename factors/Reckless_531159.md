# Reckless

[← factors](README.md)

JP 無鉄砲 · id `531159` · rarity 2 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## All Out

id `531159` · JP がむしゃら · internal 鲁莽

Reduces DEF by 45.

> Reduces DEF by 45.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **DEF flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Factor effect-Unconditional-Physical DEF-X — Light Red*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -45 |

  <details><summary>raw data</summary>

  element `53115901` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber -1, attributeID DEF, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-45\|2#0\|7#10000`

  </details>

