# Layered Shell

[← traits](README.md)

## Layered Shell

id `5101109` · JP 積層の角質 · internal 积层角质

While above 80% HP, reduces DMG Taken by 60%.

> While above 80% HP, reduces DMG Taken by 60%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510110901` **ChangeProperty** — 积层角质 (生命值80%以上时，免伤增加200%。) · maxCount -1, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, checkType Away, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `6000` | `1#6000\|2#0` |

## Kibo with this trait

- [Granzalos](../kibo/Granzalos.md) — fixed trait
- [Roccolo](../kibo/Roccolo.md) — fixed trait
- [Senzaro](../kibo/Senzaro.md) — fixed trait
