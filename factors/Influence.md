# Influence

[← factors](README.md)

JP 影響力 · id `533805` · rarity 6 · type Damage Boost

## Influence

id `533805` · JP 影響力 · internal 影响力

Increases allied Kibo Skill Cooldown Efficiency by 10% and Kibo Special Skill DMG by 20%. Does not stack.

> Increases allied Kibo Skill Cooldown Efficiency by 10% and Kibo Special Skill DMG by 20%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `533805001` | ChangeProperty | 全队奇波冷却缩减+4.0% | -0.001 s | maxCount -1, combineType Cover, attributeID CD_SKILL, calculateType Percentage, elementType ChangePropertyElement | `1#-400\|2#0` |
| `533805002` | ChangeProperty | 全队奇波特技伤害+3.0% | -0.001 s | maxCount -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement | `1#300\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

