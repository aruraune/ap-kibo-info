# Weakness

[← factors](README.md)

JP 脱力 · id `531069` · rarity 1 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## Weakness

id `531069` · JP 脱力 · internal 脱力

After using a Kibo Special Skill, reduces CRIT Rate by 1.7% for 8s.

> After using a Kibo Special Skill, reduces CRIT Rate by 1.7% for 8s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `53106902` **ChangeProperty** — 因子效果-大招-暴击率-X (深红) · combineType Coexist, combineNumber -1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-170` | `1#-170\|2#0\|7#10000` |

