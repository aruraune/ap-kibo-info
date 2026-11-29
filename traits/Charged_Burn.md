# Charged Burn

[← traits](README.md)

## Charged Burn

id `520168` · JP チャージ燃焼 · internal 蓄力燃烧

20s after combat starts, gains "Low Heat", increasing CRIT Rate by 5%. At 40s, gains "High Heat", raising that CRIT Rate bonus to 10%.

> 20s after combat starts, gains "Low Heat", increasing CRIT Rate by 5%. At 40s, gains "High Heat", raising that CRIT Rate bonus to 10%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `520168003` | ChangeProperty | 缓慢燃烧-效果1 (暴击率增加) | -0.001 s | combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#500\|2#0` |
| `520168005` | ChangeProperty | 缓慢燃烧-效果2 (暴击率增加) | -0.001 s | combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#1000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Bomark](../kibo/Bomark.md) — fixed trait
- [Maelshark](../kibo/Maelshark.md) — fixed trait
- [Rageshark](../kibo/Rageshark.md) — fixed trait
