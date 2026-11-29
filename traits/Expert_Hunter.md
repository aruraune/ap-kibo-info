# Expert Hunter

[← traits](README.md)

## Expert Hunter

id `5101305` · JP 熟練ハンター · internal 资深猎手

Increases this Kibo's ATK by 15% when attacking a Broken enemy.

> Increases this Kibo's ATK by 15% when attacking a Broken enemy.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510130501` | ChangeProperty | 暴脾气 (攻击Break的敌人时，攻击增加30%。) | -0.001 s | maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#1500\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Airo](../kibo/Airo.md) — fixed trait
- [Giganshaula](../kibo/Giganshaula.md) — fixed trait
- [Trimanda](../kibo/Trimanda.md) — fixed trait
