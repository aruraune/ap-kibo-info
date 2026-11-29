# Water-Storing Throat

[← traits](README.md)

## Water-Storing Throat

id `5101225` · JP 蓄水の喉 · internal 蓄水喉

Increases this Kibo's Water DMG by 14%.

> Increases this Kibo's Water DMG by 14%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510122501` | ChangeProperty | 蓄水喉 (每隔20秒，自身获得水属性伤害提升大，持续5秒) | -0.001 s | maxCount -1, combineType Cover, attributeID WATER_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Flyly](../kibo/Flyly.md) — fixed trait
- [Pyonru](../kibo/Pyonru.md) — fixed trait
- [Staray](../kibo/Staray.md) — fixed trait
