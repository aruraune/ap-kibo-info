# Spinning Wheels

[← factors](README.md)

JP 空回り · id `531067` · rarity 2 · type Self-Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%)

## Spinning Wheels

id `531067` · JP 空回り · internal 用力过猛

After using a Kibo Special Skill, reduces ATK by 1.5% for 8s.

> After using a Kibo Special Skill, reduces ATK by 1.5% for 8s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `53106702` **ChangeProperty** — 因子效果-大招-攻%+X (浅红) · combineType Coexist, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 8 s | `-150/10000` | `1#-150\|2#0\|7#10000` |

