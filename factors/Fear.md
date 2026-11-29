# Fear

[← factors](README.md)

JP 恐怖 · id `531123` · rarity 2 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## Fear

id `531123` · JP 恐怖 · internal 恐惧

Reduces this Kibo's ATK by 1.5%.

> Reduces this Kibo's ATK by 1.5%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `53112301` **ChangeProperty** — 因子效果-无条件-攻%-X (浅红) · combineType Coexist, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-150/10000` | `1#-150\|2#0\|7#10000` |

