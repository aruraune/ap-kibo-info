# Lief

[← traits](README.md)

## Lief

id `5101318` · JP リィフ · internal 花灵

Reduces this Kibo's CRIT DMG by 10% and increases EX Power for this Kibo and partner by 13%.

> Reduces this Kibo's CRIT DMG by 10% and increases EX Power for this Kibo and partner by 13%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510131801` | ChangeProperty | 花灵 (暴击技巧下降20%，自身及搭档的调谐强度增加30%。) | -0.001 s | maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement | `1#-1000\|2#0` |
| `510131802` | ChangeProperty | 花灵 (自身及搭档的调谐强度增加30%。) | -0.001 s | maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement | `1#1300\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Fulief](../kibo/Fulief.md) — fixed trait
- [Fumo](../kibo/Fumo.md) — fixed trait
- [Furnefi](../kibo/Furnefi.md) — fixed trait
- [Reemo](../kibo/Reemo.md) — fixed trait
- [Rulief](../kibo/Rulief.md) — fixed trait
- [Rulnefi](../kibo/Rulnefi.md) — fixed trait
