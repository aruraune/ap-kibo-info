# Acidic Fluids

[← traits](README.md)

## Acidic Fluids

id `5101319` · JP 強酸の体液 · internal 强酸体液

Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

> Dealing DMG has a 30% chance to inflict "Curse" on an enemy. Deals Non-elemental DMG equal to 4% of this Kibo's ATK every 2s and, after 10s, deals 1 additional instance of DMG equal to 12% of this Kibo's ATK. Lasts 10s. Only 1 instance of this effect can be active at a time.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510131902` | ChangeProperty | 每秒减少目标100%自身破韧值的韧性 | 10 s | maxCount -1, combineType Cover, frequency 1, attributeID BREAK_VALUE, calculateType Extra, elementType ChangePropertyElement | `1#-10000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Cheeky](../kibo/Cheeky.md) — fixed trait
- [Cheshabat](../kibo/Cheshabat.md) — fixed trait
- [Drogeco](../kibo/Drogeco.md) — fixed trait
- [Followg](../kibo/Followg.md) — fixed trait
- [Titterbat](../kibo/Titterbat.md) — fixed trait
