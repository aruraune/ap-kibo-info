# Gloom Aura

[← traits](README.md)

## Gloom Aura

id `5101312` · JP 幽闇のオーラ · internal 幽暗氛围

After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

> After using a Kibo Special Skill, increases this Kibo's and partner Dark DMG Dealt by 14% for 15s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510131202` | ChangeProperty | 自身及搭档获得暗属性伤害提升10%，持续15秒。 | 15 s | maxCount -1, combineType Cover, attributeID DARK_SHOOTDMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#1400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Big Chalky & Inky](../kibo/Big_Chalky__Inky.md) — fixed trait
- [Gururu](../kibo/Gururu.md) — fixed trait
- [Lan Xiangzi](../kibo/Lan_Xiangzi.md) — fixed trait
- [Nebulion](../kibo/Nebulion.md) — fixed trait
