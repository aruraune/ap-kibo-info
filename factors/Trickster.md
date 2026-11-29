# Trickster

[← factors](README.md)

JP 曲者 · id `536003` · rarity 5 · type Target Debuffs

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Trickster

id `536003` · JP 曲者 · internal 狡黠如风

When this Kibo deals DMG, has a 5% chance to reduce enemy DEF by 17% for 10s.

> When this Kibo deals DMG, has a 5% chance to reduce enemy DEF by 17% for 10s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536003002` | ChangeProperty | 防御下降10%，持续10秒 | 10 s | maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#-1700\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

