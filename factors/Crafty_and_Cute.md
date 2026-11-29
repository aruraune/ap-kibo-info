# Crafty and Cute

[← factors](README.md)

JP あざとかわいい · id `536005` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Crafty and Cute

id `536005` · JP あざとかわいい · internal 萌萌甜心

When this Kibo uses its Kibo Special Skill, increases its CRIT Rate by 3.8% for 30s. Max 5 stacks.

> When this Kibo uses its Kibo Special Skill, increases its CRIT Rate by 3.8% for 30s. Max 5 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536005002` | ChangeProperty | 释放奇波特技时，提升暴击1%，最多叠加15层； | 30 s | maxCount -1, combineType Overlying, combineNumber 5, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#380\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo that list it

- [Velvet](../kibo/Velvet.md) — innate factor pool
