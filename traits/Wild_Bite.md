# Wild Bite

[← traits](README.md)

## Wild Bite

id `5101210` · JP 野性の咬撃 · internal 野性撕咬

Grants this Kibo 7% Lifesteal.

> Grants this Kibo 7% Lifesteal.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510121001` **ChangeProperty** — 吸血牙 (自身吸血增加15%) · maxCount -1, combineType Cover, attributeID LEECH, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `700` | `1#700\|2#0` |

## Kibo with this trait

- [Batty](../kibo/Batty.md) — fixed trait
- [Dur](../kibo/Dur.md) — fixed trait
- [Harcha](../kibo/Harcha.md) — fixed trait
- [Niybat](../kibo/Niybat.md) — fixed trait
- [Shadiva](../kibo/Shadiva.md) — fixed trait
- [Vespervamp](../kibo/Vespervamp.md) — fixed trait
