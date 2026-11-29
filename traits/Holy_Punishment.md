# Holy Punishment

[← traits](README.md)

## Holy Punishment

id `520171` · JP 聖なる懲戒 · internal 神圣惩戒

Enemies hit by its Kibo Special Skill take 1.4% more Light DMG for 24s. Max 10 stacks.

> Enemies hit by its Kibo Special Skill take 1.4% more Light DMG for 24s. Max 10 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `520171002` | ChangeProperty | 降低被专属技能命中的敌人光属性抗性4.3%，最多叠加10层，持续5S， | 24 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-140\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Royle](../kibo/Royle.md) — fixed trait
