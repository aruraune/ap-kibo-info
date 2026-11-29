# First Strike Fang

[← traits](README.md)

## First Strike Fang

id `5101306` · JP 先制の牙 · internal 先制之牙

After entering combat, increases DEF Penetration by 40% for 16s.

> After entering combat, increases DEF Penetration by 40% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510130601` | ChangeProperty | 先制之牙 (对生命值高于70%的目标，防御穿透增加30%) | 16 s | maxCount -1, combineType Cover, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement | `1#4000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Luporime](../kibo/Luporime.md) — fixed trait
- [Mohunga](../kibo/Mohunga.md) — fixed trait
- [Salamand](../kibo/Salamand.md) — fixed trait
- [Ysgar](../kibo/Ysgar.md) — fixed trait
