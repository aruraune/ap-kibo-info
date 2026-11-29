# Iron Hooves

[← traits](README.md)

## Iron Hooves

id `5101218` · JP 鉄の蹄 · internal 铁蹄

Scoring a critical hit increases Break Efficiency by 30% for 5s.

> Scoring a critical hit increases Break Efficiency by 30% for 5s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510121802` | ChangeProperty | 自身破韧效率提高30%，持续5秒 | 5 s | maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement | `1#3000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Heavylo](../kibo/Heavylo.md) — fixed trait
- [Ponylo](../kibo/Ponylo.md) — fixed trait
