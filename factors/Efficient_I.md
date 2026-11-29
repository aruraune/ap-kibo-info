# Efficient I

[← factors](README.md)

JP 手際・普通 · id `532056` · rarity 3 · type Damage Boost

Mutates into: [Efficient II](Efficient_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Efficient I

id `532056` · JP 手際・普通 · internal 利落·普通

At the start of battle, increases this Kibo's ATK and DEF by 5% each for 15s.

> At the start of battle, increases this Kibo's ATK and DEF by 5% each for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `532056002` | ChangeProperty | 战斗开始的15秒内，攻击提高5% | 15 s | maxCount -1, combineType Cover, combineNumber 5, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#500\|2#0` |
| `532056003` | ChangeProperty | 战斗开始的15秒内，防御提升5% | 15 s | maxCount -1, combineType Cover, combineNumber 5, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#500\|7#10000` |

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
