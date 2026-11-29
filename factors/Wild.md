# Wild

[← factors](README.md)

JP ワイルド · id `533812` · rarity 6 · type Damage Boost

## Wild

id `533812` · JP ワイルド · internal 狂野心性

Increases this Kibo's Kibo Special Skill DMG by 37.5%. Using a Kibo Special Skill consumes 4% of current HP.

> Increases this Kibo's Kibo Special Skill DMG by 37.5%. Using a Kibo Special Skill consumes 4% of current HP.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `533812002` | Damage | 消耗4%当前生命值 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#-400\|2#0` |
| `533812003` | ChangeProperty | 特技伤害提高15% | -0.001 s | maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#1500\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

