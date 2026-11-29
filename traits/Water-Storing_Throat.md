# Water-Storing Throat

[← traits](README.md)

## Water-Storing Throat

id `5101225` · JP 蓄水の喉 · internal 蓄水喉

Increases this Kibo's Water DMG by 14%.

> Increases this Kibo's Water DMG by 14%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510122501` **ChangeProperty** — 蓄水喉 (每隔20秒，自身获得水属性伤害提升大，持续5秒) · maxCount -1, combineType Cover, attributeID WATER_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `1400` | `1#1400\|2#0` |

## Kibo with this trait

- [Flyly](../kibo/Flyly.md) — fixed trait
- [Pyonru](../kibo/Pyonru.md) — fixed trait
- [Staray](../kibo/Staray.md) — fixed trait
