# Arrival of Winter

[← factors](README.md)

JP 冬の訪れ · id `536013` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Arrival of Winter

id `536013` · JP 冬の訪れ · internal 逐冬

Deals 20% more DMG to enemies affected by "Freeze".

> Deals 20% more DMG to enemies affected by "Freeze".

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `536013002` **ChangeProperty** — 对【冰冻】单位伤害增加20% · maxCount -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2000` | `1#2000\|2#0` |

