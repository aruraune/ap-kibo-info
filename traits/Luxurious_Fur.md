# Luxurious Fur

[← traits](README.md)

## Luxurious Fur

id `5101111` · JP 豪奢な毛皮 · internal 华贵皮毛

Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

> Grants Crowd Control Immunity. After using a Kibo Special Skill, increases all allies' CRIT DMG by 6.5% and EX CRIT Rate by 6.5% for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510111102` | ChangeProperty | 爆伤提升15% | 15 s | maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement | `1#650\|2#0` |
| `510111103` | ChangeProperty | 🇰超限会心提升15% | 15 s | maxCount -1, combineType Cover, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement | `1#650\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Flattail](../kibo/Flattail.md) — fixed trait
- [Kronek](../kibo/Kronek.md) — fixed trait
- [Leafo](../kibo/Leafo.md) — fixed trait
- [Reidos](../kibo/Reidos.md) — fixed trait
