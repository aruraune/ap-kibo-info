# Ghostfire

[← traits](README.md)

## Ghostfire

id `5101317` · JP 幽火 · internal 幽火

Increases all allies' CRIT Rate by 9.5%.

> Increases all allies' CRIT Rate by 9.5%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510131701` **ChangeProperty** — 幽火 (全队暴击率+10%) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `950` | `1#950\|2#0` |

## Kibo with this trait

- [Inkchalk Haunt](../kibo/Inkchalk_Haunt.md) — fixed trait
- [Inky & Chalky](../kibo/Inky__Chalky.md) — fixed trait
