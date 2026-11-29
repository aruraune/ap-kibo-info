# Great Fortune

[← factors](README.md)

JP 強運 · id `536006` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Great Fortune

id `536006` · JP 強運 · internal 好运常在

Increases all allies' CRIT DMG by 30%. Does not stack.

> Increases all allies' CRIT DMG by 30%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536006002` | ChangeProperty | 在场单位，暴击伤害提升30% | -0.001 s | maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement | `1#3000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

