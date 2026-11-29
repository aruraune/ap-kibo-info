# Hunter's Nose

[← traits](README.md)

## Hunter's Nose

id `5101209` · JP ハンターの嗅覚 · internal 猎手嗅觉

Deals 14% more DMG to targets taking damage over time.

> Deals 14% more DMG to targets taking damage over time.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510120901` | ChangeProperty | 猎手嗅觉 (目标有负面状态时，伤害提升15%;) | -0.001 s | maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#1400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Schnelf](../kibo/Schnelf.md) — fixed trait
- [Sweega](../kibo/Sweega.md) — fixed trait
- [Ur](../kibo/Ur.md) — fixed trait
- [Ur](../kibo/Ur_501017.md) — fixed trait
