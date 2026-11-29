# Knowing Gaze

[← traits](README.md)

## Knowing Gaze

id `5101642` · JP 知恵の眼差し · internal 睿智眼神

When using a Kibo Special Skill, has a 20% chance to gain "Remarkable Intellect", increasing the DMG of this use of the skill by 20%.

> When using a Kibo Special Skill, has a 20% chance to gain "Remarkable Intellect", increasing the DMG of this use of the skill by 20%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510164204` | ChangeProperty | 超级好运-光属性伤害提升 (光属性伤害增幅增加15%) | 16 s | combineType Cover, combineNumber 1, frequency -1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#1500\|2#0` |
| `510164205` | ChangeProperty | 超级好运-超级智慧 (超级智慧告诉我要使用超级力量了) | 16 s | combineType Cover, combineNumber 1, frequency -1, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, exitBattleClear True, elementType ChangePropertyElement | `1#2000\|2#0` |
| `510164206` | ChangeProperty | 超级好运-爆伤提升 (爆伤提升15%) | 16 s | combineType Cover, combineNumber 1, frequency -1, attributeID CRI_DMG, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#1500\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Yellow Albi](../kibo/Yellow_Albi.md) — fixed trait
- [Yellowda](../kibo/Yellowda.md) — fixed trait
