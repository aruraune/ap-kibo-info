# Polarizing Hide

[← traits](README.md)

## Polarizing Hide

id `5101311` · JP 偏光表皮 · internal 折光表皮

Increases all allies' Light EX DMG by 22%.

> Increases all allies' Light EX DMG by 22%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510131101` **ChangeProperty** — 折光皮毛 (全队光超限伤害提高20%。) · maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement
  - amount: formula 3 `A/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2200/10000` | `1#2200\|2#0` |

## Kibo with this trait

- [Trango](../kibo/Trango.md) — fixed trait
