# Pull of Starlight

[← factors](README.md)

JP 星灯りの引力 · id `536001` · rarity 5 · type Special Effects

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Pull of Starlight

id `536001` · JP 星灯りの引力 · internal 星光引力

After using a Kibo Special Skill, increases this Kibo's Energy recovery rate by 19% for 16s.

> After using a Kibo Special Skill, increases this Kibo's Energy recovery rate by 19% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536001002` | ChangeProperty | 回蓝效率提升19% | 16 s | maxCount -1, combineType Cover, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement | `1#1900\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo that list it

- [Nebulion](../kibo/Nebulion.md) — innate factor pool
