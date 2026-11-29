# Forest Blessing

[← traits](README.md)

## Forest Blessing

id `5101307` · JP 森の祝福 · internal 森林祝福

Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

> Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510130702` **ChangeProperty** — 全队木属性单位增加7%超限会心，持续20秒。 · maxCount -1, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 20 s | `700` | `1#700\|2#0` |

## Kibo with this trait

- [Browdy](../kibo/Browdy.md) — fixed trait
- [Foundy](../kibo/Foundy.md) — fixed trait
- [Kinoka](../kibo/Kinoka.md) — fixed trait
