# Proactive II

[← factors](README.md)

JP 行動派・優良 · id `532060` · rarity 4 · type Damage Boost

Mutates into: [Proactive III](Proactive_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Proactive II

id `532060` · JP 行動派・優良 · internal 行动派·优良

Every 10 times this Kibo deals DMG, increases its ATK by 13.1% for 8s. Does not stack.

> Every 10 times this Kibo deals DMG, increases its ATK by 13.1% for 8s. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `532060002` | ChangeProperty | 攻击力上升30%，持续到战斗结束 | 8 s | maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#1310\|2#0` |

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
