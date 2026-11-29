# Composure

[← factors](README.md)

JP 冷静沈着 · id `533814` · rarity 6 · type Damage Boost

## Composure

id `533814` · JP 冷静沈着 · internal 沉稳扎实

Reduces this Kibo's Kibo Special Skill DMG by 7.5% and increases Break Efficiency by 250%.

> Reduces this Kibo's Kibo Special Skill DMG by 7.5% and increases Break Efficiency by 250%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `533814001` | ChangeProperty | 特技伤害-5% | -0.001 s | maxCount -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#-500\|2#0` |
| `533814002` | ChangeProperty | 破韧效率+10% | -0.001 s | maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement | `1#1000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

