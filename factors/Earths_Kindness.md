# Earth's Kindness

[← factors](README.md)

JP 大地の慈愛 · id `536012` · rarity 5 · type Survivability

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Earth's Kindness

id `536012` · JP 大地の慈愛 · internal 丰穗仁心

Increases all allies' Healing Received by 20%. Does not stack.

> Increases all allies' Healing Received by 20%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536012001` | ChangeProperty | 神佑丰泽 (全队受治疗效果提升10%；) | -0.001 s | maxCount -1, combineType Cover, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo that list it

- [Seresha](../kibo/Seresha.md) — innate factor pool
