# Heavy Wave

[← traits](README.md)

## Heavy Wave

id `5101607` · JP 重波 · internal 层浪

Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

> Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510160702` | ChangeProperty | 全队水属性的队友伤害提升 (0.7%，最高7%) | 5 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#70\|2#0` |
| `510160703` | ChangeProperty | 全队光属性的队友伤害提升 (0.7%，最高7%) | 5 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#70\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Amalteia](../kibo/Amalteia.md) — fixed trait
