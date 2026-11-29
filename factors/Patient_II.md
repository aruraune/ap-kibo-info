# Patient II

[← factors](README.md)

JP 忍耐・優良 · id `532099` · rarity 4 · type Survivability

Mutates into: [Patient III](Patient_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Patient II

id `532099` · JP 忍耐・優良 · internal 耐心·优良

Each time this Kibo uses a Skill, increases its Healing Bonus by 4% for 10s. Max 5 stacks.

> Each time this Kibo uses a Skill, increases its Healing Bonus by 4% for 10s. Max 5 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532099002` **ChangeProperty** — 每使用1次技能，治疗效果提升7%，叠加5层，持续10秒； · maxCount -1, combineType Overlying, combineNumber 5, attributeID SHOOT_HEALUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `400` | `1#400\|2#0` |

## Kibo that list it

- [Clodime](../kibo/Clodime.md) — innate factor pool
- [Mokyun](../kibo/Mokyun.md) — innate factor pool
