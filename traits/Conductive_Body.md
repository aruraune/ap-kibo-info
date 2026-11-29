# Conductive Body

[← traits](README.md)

## Conductive Body

id `5101303` · JP 導電体 · internal 导电体

Increases Lightning DMG dealt by Lightning allies by 14%.

> Increases Lightning DMG dealt by Lightning allies by 14%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510130301` | ChangeProperty | 导电体 (队伍中所有雷属性角色和奇波的雷属性伤害增加13%。) | -0.001 s | maxCount -1, combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Electrily](../kibo/Electrily.md) — fixed trait
- [Electrocutter](../kibo/Electrocutter.md) — fixed trait
