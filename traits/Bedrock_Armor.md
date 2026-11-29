# Bedrock Armor

[← traits](README.md)

## Bedrock Armor

id `5101309` · JP 磐岩の装甲 · internal 磐岩护甲

Increases Earth allies' ATK by 30% of this Kibo's base DEF.

> Increases Earth allies' ATK by 30% of this Kibo's base DEF.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510130901` **ChangeProperty** — 5101309 · maxCount -1, combineType Cover, attributeID ATK, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 22 `(self.DEF[4]*A)/10000`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `(self.DEF[4]*3000)/10000` | `1#3000\|2#0` |

## Kibo with this trait

- [Bromol](../kibo/Bromol.md) — fixed trait
- [Bron](../kibo/Bron.md) — fixed trait
