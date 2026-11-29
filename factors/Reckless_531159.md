# Reckless

[← factors](README.md)

JP 無鉄砲 · id `531159` · rarity 2 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## All Out

id `531159` · JP がむしゃら · internal 鲁莽

Reduces DEF by 45.

> Reduces DEF by 45.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `53115901` **ChangeProperty** — 因子效果-无条件-物防-X (浅红) · combineType Coexist, combineNumber -1, attributeID DEF, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-45` | `1#-45\|2#0\|7#10000` |

