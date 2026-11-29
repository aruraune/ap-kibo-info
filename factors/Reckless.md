# Reckless

[← factors](README.md)

JP 無鉄砲 · id `531053` · rarity 2 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## Reckless

id `531053` · JP 無鉄砲 · internal 鲁莽

At the start of battle, reduces DEF by 45 for 15s.

> At the start of battle, reduces DEF by 45 for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `53105301` **ChangeProperty** — 因子效果-开战-物防-X (浅红) · combineType Coexist, combineNumber -1, attributeID DEF, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 15 s | `-45` | `1#-45\|2#0\|7#10000` |

