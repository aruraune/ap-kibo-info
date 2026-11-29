# Water Spray

[← traits](README.md)

## Water Spray

id `5101308` · JP 飛び散る水しぶき · internal 水花四溅

After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

> After using a Kibo Special Skill, increases Water DMG dealt by all allies by 2.9%, up to 29%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510130802` **ChangeProperty** — 全队水属性伤害提高2%，最高提高20% · maxCount -1, combineType Overlying, combineNumber 10, attributeID WATER_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `290` | `1#290\|2#0` |

## Kibo with this trait

- [Bluda](../kibo/Bluda.md) — fixed trait
- [Blue Signa](../kibo/Blue_Signa.md) — fixed trait
- [Kaea](../kibo/Kaea.md) — fixed trait
