# Ancient Bloodline

[← traits](README.md)

## Ancient Bloodline

id `5101602` · JP 太古の血脈 · internal 远古血脉

All allies become immune to "Laceration" and "Poison".

> All allies become immune to "Laceration" and "Poison".

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510160201` **Immune** — 远古血脉 (全队免疫流血、中毒效果。) · maxCount -1, combineType Cover, elementType ImmuneElement
  - duration ms: formula 5 `A`

  | Lv | duration |  | valueParam |
  |---|---|---|
  | 1 | -0.001 s |  | `1#-1\|2#0` |

## Kibo with this trait

- [Amalteia](../kibo/Amalteia.md) — fixed trait
