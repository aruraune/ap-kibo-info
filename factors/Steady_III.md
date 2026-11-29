# Steady III

[← factors](README.md)

JP 堅実・卓越 · id `532064` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Steady III

id `532064` · JP 堅実・卓越 · internal 稳健·卓越

Every 10s, increases this Kibo's ATK and DEF by 10% each for 5s.

> Every 10s, increases this Kibo's ATK and DEF by 10% each for 5s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `532064002` | ChangeProperty | 攻击提高10%，持续5秒 | 5 s | maxCount -1, combineType Cover, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1000\|2#0` |
| `532064003` | ChangeProperty | 增加防御10%，持续5秒 | 5 s | maxCount -1, combineType Cover, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#1000\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo that list it

- [Boaraga](../kibo/Boaraga.md) — innate factor pool
- [Bromol](../kibo/Bromol.md) — innate factor pool
- [Bron](../kibo/Bron.md) — innate factor pool
- [Heavylo](../kibo/Heavylo.md) — innate factor pool
- [King Raga](../kibo/King_Raga.md) — innate factor pool
- [Nyahoo](../kibo/Nyahoo.md) — innate factor pool
- [Owlnighter](../kibo/Owlnighter.md) — innate factor pool
- [Ponylo](../kibo/Ponylo.md) — innate factor pool
