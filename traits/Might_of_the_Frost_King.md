# Might of the Frost King

[← traits](README.md)

## Might of the Frost King

id `5101643` · JP 極寒の王威 · internal 极寒王威

When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

> When dealing DMG, inflicts 1 stack of "Frigid Pressure". Each 1 stack increases enemy Ice DMG Taken by 0.5% (max 5 stacks, lasts 16s). The increase rises by 0.2% per 100 of this Kibo's base EX Power, up to 2.7%. At 5 stacks, inflicts "Freeze", preventing the enemy from acting for 2s (Cooldown: 30s per enemy).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `520201028` | ChangeProperty | 冰河诅咒-冰元素抗性下降 (冰元素抗性下降【5%+超限强度/100*2%】，持续16秒) | 16 s | combineType Overlying, combineNumber 5, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-1467\|2#-270\|7#10000\|8#-50` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Jadeion](../kibo/Jadeion.md) — fixed trait
