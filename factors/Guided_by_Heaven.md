# Guided by Heaven

[← factors](README.md)

JP 天の導き · id `536009` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Guided by Heaven

id `536009` · JP 天の導き · internal 应天而行

While a weather effect is active, increases this Kibo's ATK by 20%. This bonus ends when the weather effect ends.

> While a weather effect is active, increases this Kibo's ATK by 20%. This bonus ends when the weather effect ends.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536009001` | ChangeProperty | 气象掌控 (处于任何天气状态，攻击提高20%；) | — | combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#100\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

