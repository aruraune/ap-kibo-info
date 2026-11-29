# Soul of Steel

[← factors](README.md)

JP 鋼の魂 · id `536028` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Soul of Steel

id `536028` · JP 鋼の魂 · internal 顽强斗志

While this Kibo is below 50% HP, increases its ATK by 28.5%.

> While this Kibo is below 50% HP, increases its ATK by 28.5%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `536028002` | ChangeProperty | 生命低于50%时，攻击提高28.5% | 1.2 s | maxCount 1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#2850\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo that list it

- [Airo](../kibo/Airo.md) — innate factor pool
- [Giganshaula](../kibo/Giganshaula.md) — innate factor pool
- [Trimanda](../kibo/Trimanda.md) — innate factor pool
