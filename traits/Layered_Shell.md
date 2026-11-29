# Layered Shell

[← traits](README.md)

## Layered Shell

id `5101109` · JP 積層の角質 · internal 积层角质

While above 80% HP, reduces DMG Taken by 60%.

> While above 80% HP, reduces DMG Taken by 60%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510110901` | ChangeProperty | 积层角质 (生命值80%以上时，免伤增加200%。) | -0.001 s | maxCount -1, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, checkType Away, elementType ChangePropertyElement | `1#6000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Granzalos](../kibo/Granzalos.md) — fixed trait
- [Roccolo](../kibo/Roccolo.md) — fixed trait
- [Senzaro](../kibo/Senzaro.md) — fixed trait
