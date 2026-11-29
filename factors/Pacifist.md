# Pacifist

[← factors](README.md)

JP 平和主義 · id `531035` · rarity 1 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## Pacifist

id `531035` · JP 平和主義 · internal 和平主义

While at full HP, reduces this Kibo's CRIT Rate by 1.7%.

> While at full HP, reduces this Kibo's CRIT Rate by 1.7%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `53103502` **ChangeProperty** — 因子效果-无伤-暴击率+X (深红) · combineType Cover, combineNumber -1, frequency 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `-170` | `1#-170\|2#0\|7#10000` |

