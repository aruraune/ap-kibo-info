# Efficient III

[← factors](README.md)

JP 手際・卓越 · id `532058` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Efficient III

id `532058` · JP 手際・卓越 · internal 利落·卓越

At the start of battle, increases this Kibo's ATK and DEF by 10% each for 15s.

> At the start of battle, increases this Kibo's ATK and DEF by 10% each for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `532058002` | ChangeProperty | 战斗开始的15秒内，破韧效率提升20% | 15 s | maxCount -1, combineType Cover, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement | `1#6200\|2#0` |
| `532058003` | ChangeProperty | 战斗开始的15秒内，攻击提高10% | 15 s | maxCount -1, combineType Cover, combineNumber 5, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#1000\|7#10000` |
| `532058004` | ChangeProperty | 战斗开始的15秒内，防御提高10% | 15 s | maxCount -1, combineType Cover, combineNumber 1, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#1000\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo that list it

- [Bluda](../kibo/Bluda.md) — innate factor pool
- [Blue Signa](../kibo/Blue_Signa.md) — innate factor pool
- [Chofuko](../kibo/Chofuko.md) — innate factor pool
- [Chonoko](../kibo/Chonoko.md) — innate factor pool
- [Fireraga](../kibo/Fireraga.md) — innate factor pool
- [Flame Raga](../kibo/Flame_Raga.md) — innate factor pool
- [Garlicbird](../kibo/Garlicbird.md) — innate factor pool
- [Garlicfluff](../kibo/Garlicfluff.md) — innate factor pool
- [Yellow Albi](../kibo/Yellow_Albi.md) — innate factor pool
- [Yellowda](../kibo/Yellowda.md) — innate factor pool
