# Wind Pressure

[← traits](README.md)

## Wind Pressure

id `5101322` · JP 風圧 · internal 风压

After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

> After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510132202` | ChangeProperty | 自身及搭档获得风属性伤害提升小，持续8秒； | 8 s | maxCount -1, combineType Cover, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#900\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Heidi](../kibo/Heidi.md) — fixed trait
- [Mokyun](../kibo/Mokyun.md) — fixed trait
- [Wingriff](../kibo/Wingriff.md) — fixed trait
