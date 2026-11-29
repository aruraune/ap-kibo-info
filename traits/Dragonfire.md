# Dragonfire

[← traits](README.md)

## Dragonfire

id `520169` · JP 竜炎 · internal 龙炎

At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

> At the start of battle, increases its Kibo Special Skill DMG by 54%. The bonus drops by 18% after each use of the Kibo Special Skill, up to 3 times.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `520169002` | ChangeProperty | 专属技能伤害增加60% | -0.001 s | maxCount -1, combineType Cover, combineNumber 1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, exitBattleClear True, elementType ChangePropertyElement | `1#5400\|2#0` |
| `520169004` | ChangeProperty | -18增伤 | -0.001 s | maxCount -1, combineType Overlying, combineNumber 3, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, exitBattleClear True, elementType ChangePropertyElement | `1#-1800\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Drablaze](../kibo/Drablaze.md) — fixed trait
- [Draforg](../kibo/Draforg.md) — fixed trait
- [Draphy](../kibo/Draphy.md) — fixed trait
- [Seaclid](../kibo/Seaclid.md) — fixed trait
