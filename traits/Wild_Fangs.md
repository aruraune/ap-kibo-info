# Wild Fangs

[← traits](README.md)

## Wild Fangs

id `5101211` · JP 野生の牙 · internal 獠牙

Increases CRIT DMG by 32% when dealing DMG to Broken enemies.

> Increases CRIT DMG by 32% when dealing DMG to Broken enemies.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510121101` **ChangeProperty** — 攻击Break敌人时，暴伤提高20% · maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID CRI_DMG, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `3200` | `1#3200\|2#0` |

## Kibo with this trait

- [Chiko](../kibo/Chiko.md) — fixed trait
- [Galtigar](../kibo/Galtigar.md) — fixed trait
- [Teaga](../kibo/Teaga.md) — fixed trait
