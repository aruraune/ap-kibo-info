# Fighting Spirit I

[← factors](README.md)

JP 闘志・普通 · id `532041` · rarity 3 · type Damage Boost

Mutates into: [Fighting Spirit II](Fighting_Spirit_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Fighting Spirit I

id `532041` · JP 闘志・普通 · internal 奋发·普通

After this Kibo deals DMG, increases its ATK by 0.4% for 16s, up to 8%.

> After this Kibo deals DMG, increases its ATK by 0.4% for 16s, up to 8%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `532041002` | ChangeProperty | 攻击提高1%，持续16秒，最高提高20% | 16 s | maxCount -1, combineType Overlying, combineNumber 20, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#40\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo that list it

- [Autamit](../kibo/Autamit.md) — innate factor pool
- [Bomark](../kibo/Bomark.md) — innate factor pool
- [Fearclaw](../kibo/Fearclaw.md) — innate factor pool
- [Kirami](../kibo/Kirami.md) — innate factor pool
- [Maelshark](../kibo/Maelshark.md) — innate factor pool
- [Nightmit](../kibo/Nightmit.md) — innate factor pool
- [Rageshark](../kibo/Rageshark.md) — innate factor pool
- [Scareclaw](../kibo/Scareclaw.md) — innate factor pool
- [Starmy](../kibo/Starmy.md) — innate factor pool
