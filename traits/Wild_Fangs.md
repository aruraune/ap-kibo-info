# Wild Fangs

[← traits](README.md)

## Wild Fangs

id `5101211` · JP 野生の牙 · internal 獠牙

Increases CRIT DMG by 32% when dealing DMG to Broken enemies.

> Increases CRIT DMG by 32% when dealing DMG to Broken enemies.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510121101` | ChangeProperty | 攻击Break敌人时，暴伤提高20% | -0.001 s | maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID CRI_DMG, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#3200\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Chiko](../kibo/Chiko.md) — fixed trait
- [Galtigar](../kibo/Galtigar.md) — fixed trait
- [Teaga](../kibo/Teaga.md) — fixed trait
