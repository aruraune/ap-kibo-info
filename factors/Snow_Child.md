# Snow Child

[← factors](README.md)

JP 雪の子 · id `536014` · rarity 5 · type Target Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Snow Child

id `536014` · JP 雪の子 · internal 恋雪

When a Kibo Special Skill hits an enemy, increases that enemy's Ice DMG Taken by 20% for 16s.

> When a Kibo Special Skill hits an enemy, increases that enemy's Ice DMG Taken by 20% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536014002` | ChangeProperty | 特技伤害对目标附加冰元素抗性-50% | 16 s | maxCount -1, combineType Cover, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-5000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

