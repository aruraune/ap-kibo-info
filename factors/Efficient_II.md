# Efficient II

[← factors](README.md)

JP 手際・優良 · id `532057` · rarity 4 · type Damage Boost

Mutates into: [Efficient III](Efficient_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Efficient II

id `532057` · JP 手際・優良 · internal 利落·优良

At the start of battle, increases this Kibo's ATK and DEF by 7.5% each for 15s.

> At the start of battle, increases this Kibo's ATK and DEF by 7.5% each for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `532057002` | ChangeProperty | 战斗开始的15秒内，破韧效率提升15% | 15 s | maxCount -1, combineType Cover, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#4600\|2#0` |
| `532057003` | ChangeProperty | 战斗开始的15秒内，攻击提高7.5% | 15 s | maxCount -1, combineType Cover, combineNumber 5, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#750\|7#10000` |
| `532057004` | ChangeProperty | 战斗开始的15秒内，防御提高7.5% | 15 s | maxCount -1, combineType Cover, combineNumber 5, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#750\|7#10000` |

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
