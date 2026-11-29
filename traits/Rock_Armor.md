# Rock Armor

[← traits](README.md)

## Rock Armor

id `5101107` · JP 岩甲 · internal 岩甲

Increases own DEF by 28%.

> Increases own DEF by 28%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510110701` **ChangeProperty** — 岩甲 (自身防御力上升50%。) · maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2800/10000` | `1#2800\|2#0` |

## Kibo with this trait

- [Fidro](../kibo/Fidro.md) — fixed trait
- [Firock](../kibo/Firock.md) — fixed trait
- [Seadro](../kibo/Seadro.md) — fixed trait
- [Searock](../kibo/Searock.md) — fixed trait
