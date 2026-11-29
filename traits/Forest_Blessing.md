# Forest Blessing

[← traits](README.md)

## Forest Blessing

id `5101307` · JP 森の祝福 · internal 森林祝福

Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

> Gaining Wood Mark increases Wood allies' EX CRIT Rate by 7% for 20s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510130702` | ChangeProperty | 全队木属性单位增加7%超限会心，持续20秒。 | 20 s | maxCount -1, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement | `1#700\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Browdy](../kibo/Browdy.md) — fixed trait
- [Foundy](../kibo/Foundy.md) — fixed trait
- [Kinoka](../kibo/Kinoka.md) — fixed trait
