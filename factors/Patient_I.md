# Patient I

[← factors](README.md)

JP 忍耐・普通 · id `532098` · rarity 3 · type Survivability

Mutates into: [Patient II](Patient_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Patient I

id `532098` · JP 忍耐・普通 · internal 耐心·普通

Each time this Kibo uses a Skill, increases its Healing Bonus by 2.6% for 10s. Max 5 stacks.

> Each time this Kibo uses a Skill, increases its Healing Bonus by 2.6% for 10s. Max 5 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `532098002` **ChangeProperty** — 每使用1次技能，治疗效果提升5%，叠加5层，持续10秒； · maxCount -1, combineType Overlying, combineNumber 5, attributeID SHOOT_HEALUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 10 s | `260` | `1#260\|2#0` |

## Kibo that list it

- [Clodime](../kibo/Clodime.md) — innate factor pool
- [Mokyun](../kibo/Mokyun.md) — innate factor pool
