# Inspiring Grain

[← traits](README.md)

## Inspiring Grain

id `5101405` · JP 鼓舞の穀粒 · internal 振奋谷粒

When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

> When using a Kibo Special Skill, heals this Kibo and partner for 15% of their Max HP and increases CRIT Rate by 4% for 5s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510140502` | ChangeProperty | 并获得暴击提升10%，持续5秒； | 5 s | maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#400\|2#0` |
| `510140503` | Damage | 搭档及自身恢复25%最大生命值 | n/a | maxCount -1, combineType Coexist, elementType DamageElement | `1#1500\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Graintarg](../kibo/Graintarg.md) — fixed trait
- [Grainy](../kibo/Grainy.md) — fixed trait
- [Grenard](../kibo/Grenard.md) — fixed trait
