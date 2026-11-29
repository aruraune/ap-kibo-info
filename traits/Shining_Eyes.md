# Shining Eyes

[← traits](README.md)

## Shining Eyes

id `5101222` · JP 輝く瞳 · internal 辉瞳

Deals 14% more DMG to Dark enemies.

> Deals 14% more DMG to Dark enemies.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510122201` | ChangeProperty | 辉瞳 (对暗属性敌人伤害提高20%。) | -0.001 s | maxCount -1, combineType Cover, frequency 9999999, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#1400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Downybrinny](../kibo/Downybrinny.md) — fixed trait
