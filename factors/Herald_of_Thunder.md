# Herald of Thunder

[← factors](README.md)

JP 雷鳴の遣い · id `536016` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Herald of Thunder

id `536016` · JP 雷鳴の遣い · internal 雷暴使者

When gaining a Lightning Mark, increases this Kibo's ATK by 13.5% for 16s.

> When gaining a Lightning Mark, increases this Kibo's ATK by 13.5% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536016001` | ChangeProperty | 电磁风暴 (雷元素伤害的超限会心+20%) | 16 s | maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1350\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo that list it

- [Electrily](../kibo/Electrily.md) — innate factor pool
- [Electrocutter](../kibo/Electrocutter.md) — innate factor pool
