# Blazing Sun

[← factors](README.md)

JP 烈日 · id `536020` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Blazing Sun

id `536020` · JP 烈日 · internal 炽阳

Increases all allies' Fire DMG by 5%, and increases their CRIT Rate and ATK by 5% each. Does not stack.

> Increases all allies' Fire DMG by 5%, and increases their CRIT Rate and ATK by 5% each. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536020001` | ChangeProperty | 祛魅 (团队火属性伤害提高6) | -0.001 s | maxCount -1, combineType Cover, attributeID FIRE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#500\|2#0` |
| `536020002` | ? | (no config asset) |  |  | `1#500\|2#0` |
| `536020003` | ? | (no config asset) |  |  | `1#500\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo that list it

- [Bluebloom Kit](../kibo/Bluebloom_Kit.md) — innate factor pool
- [Dreambloom Nine-Tail](../kibo/Dreambloom_Nine-Tail.md) — innate factor pool
- [Silkbloom Spiritfox](../kibo/Silkbloom_Spiritfox.md) — innate factor pool
