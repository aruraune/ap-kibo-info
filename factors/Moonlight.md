# Moonlight

[← factors](README.md)

JP 月華 · id `536022` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Moonlight

id `536022` · JP 月華 · internal 月华

Increases all allies' Light DMG by 20%. Does not stack.

> Increases all allies' Light DMG by 20%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536022001` | ChangeProperty | 圣光降临 (团队光属性伤害+10%) | -0.001 s | maxCount -1, combineType Cover, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

