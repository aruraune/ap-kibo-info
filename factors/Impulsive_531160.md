# Impulsive

[← factors](README.md)

JP 衝動的 · id `531160` · rarity 2 · type Self-Debuffs

## Impulsive

id `531160` · JP 衝動的 · internal 冲动

Reduces DEF by 45.

> Reduces DEF by 45.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `53116001` **ChangeProperty** — 因子效果-无条件-魔防-X (浅红) · combineType Coexist, combineNumber -1, attributeID MDEF, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-45` | `1#-45\|2#0\|7#10000` |

