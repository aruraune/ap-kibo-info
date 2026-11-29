# Patient II

[← factors](README.md)

JP 忍耐・優良 · id `532099` · rarity 4 · type Survivability

Mutates into: [Patient III](Patient_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Patient II

id `532099` · JP 忍耐・優良 · internal 耐心·优良

Each time this Kibo uses a Skill, increases its Healing Bonus by 4% for 10s. Max 5 stacks.

> Each time this Kibo uses a Skill, increases its Healing Bonus by 4% for 10s. Max 5 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `532099002` | ChangeProperty | 每使用1次技能，治疗效果提升7%，叠加5层，持续10秒； | 10 s | maxCount -1, combineType Overlying, combineNumber 5, attributeID SHOOT_HEALUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo that list it

- [Clodime](../kibo/Clodime.md) — innate factor pool
- [Mokyun](../kibo/Mokyun.md) — innate factor pool
