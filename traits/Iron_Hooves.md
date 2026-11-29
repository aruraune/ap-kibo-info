# Iron Hooves

[← traits](README.md)

## Iron Hooves

id `5101218` · JP 鉄の蹄 · internal 铁蹄

Scoring a critical hit increases Break Efficiency by 30% for 5s.

> Scoring a critical hit increases Break Efficiency by 30% for 5s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510121802` **ChangeProperty** — 自身破韧效率提高30%，持续5秒 · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | 5 s | `3000` | `1#3000\|2#0` |

## Kibo with this trait

- [Heavylo](../kibo/Heavylo.md) — fixed trait
- [Ponylo](../kibo/Ponylo.md) — fixed trait
