# Mind's Eye

[← traits](README.md)

## Mind's Eye

id `5101316` · JP 心眼 · internal 心眼

Increases this Kibo's CRIT DMG by 22%.

> Increases this Kibo's CRIT DMG by 22%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510131601` **ChangeProperty** — 心眼 (暴击伤害提高20%) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `2200` | `1#2200\|2#0` |

## Kibo with this trait

- [Autamit](../kibo/Autamit.md) — fixed trait
- [Azudran](../kibo/Azudran.md) — fixed trait
- [Scareclaw](../kibo/Scareclaw.md) — fixed trait
