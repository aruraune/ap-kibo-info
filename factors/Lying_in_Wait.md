# Lying in Wait

[← factors](README.md)

JP 虎視眈々 · id `536019` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Lying in Wait

id `536019` · JP 虎視眈々 · internal 伺机而动

This Kibo deals 20% more DMG to enemies taking damage over time.

> This Kibo deals 20% more DMG to enemies taking damage over time.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536019001` | ChangeProperty | 负面收割 (对持有负面效果的单位，伤害增加20%) | -0.001 s | maxCount -1, combineType Cover, frequency 9999999, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#2000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo that list it

- [Batty](../kibo/Batty.md) — innate factor pool
- [Niybat](../kibo/Niybat.md) — innate factor pool
- [Shadiva](../kibo/Shadiva.md) — innate factor pool
- [Vespervamp](../kibo/Vespervamp.md) — innate factor pool
