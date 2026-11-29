# Reverse Conversion

[← traits](README.md)

## Reverse Conversion

id `5101314` · JP 逆変換 · internal 逆向转化

Taking damage over time increases this Kibo's ATK by 10% for 15s.

> Taking damage over time increases this Kibo's ATK by 10% for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510131401` | ChangeProperty | 神秘空间 (获得Debuff时，攻击提升20%，持续15秒。) | 15 s | maxCount -1, combineType Cover, frequency -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Mimic](../kibo/Mimic.md) — fixed trait
