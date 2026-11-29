# Cheerleader II

[← factors](README.md)

JP 応援上手・優良 · id `532084` · rarity 4 · type Damage Boost

Mutates into: [Cheerleader III](Cheerleader_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Cheerleader II

id `532084` · JP 応援上手・優良 · internal 啦啦队·优良

After this Kibo uses its Kibo Special Skill, increases all allies' EX Power by 4% and EX CRIT Rate by 4% for 10s. Does not stack.

> After this Kibo uses its Kibo Special Skill, increases all allies' EX Power by 4% and EX CRIT Rate by 4% for 10s. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `532084002` | ChangeProperty | 全队超限强度提升4%，持续10秒 | 10 s | maxCount -1, combineType Cover, combineNumber 3, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#400\|2#0` |
| `532084003` | ChangeProperty | 全队超限会心提升4%，持续10秒 | 10 s | maxCount -1, combineType Cover, combineNumber 3, attributeID MASTERY_INC, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo that list it

- [Almaro](../kibo/Almaro.md) — innate factor pool
- [Cheeky](../kibo/Cheeky.md) — innate factor pool
- [Cheshabat](../kibo/Cheshabat.md) — innate factor pool
- [Cobaltag](../kibo/Cobaltag.md) — innate factor pool
- [Drogeco](../kibo/Drogeco.md) — innate factor pool
- [Fidro](../kibo/Fidro.md) — innate factor pool
- [Firock](../kibo/Firock.md) — innate factor pool
- [Followg](../kibo/Followg.md) — innate factor pool
- [Foundy](../kibo/Foundy.md) — innate factor pool
- [Frogremi](../kibo/Frogremi.md) — innate factor pool
- [Frogure](../kibo/Frogure.md) — innate factor pool
- [Grago](../kibo/Grago.md) — innate factor pool
- [Magmalos](../kibo/Magmalos.md) — innate factor pool
- [Piad](../kibo/Piad.md) — innate factor pool
- [Reidos](../kibo/Reidos.md) — innate factor pool
- [Titterbat](../kibo/Titterbat.md) — innate factor pool
