# Popping Sweetness

[← traits](README.md)

## Popping Sweetness

id `520201` · JP 弾ける甘さ · internal 弹跳甜心

Each time its Kibo Special Skill deals DMG, increases this Kibo's ATK by 0.8% for 16s. Max 20 stacks.

> Each time its Kibo Special Skill deals DMG, increases this Kibo's ATK by 0.8% for 16s. Max 20 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `520201004` | ChangeProperty | 星光汇聚-效果 | 16 s | maxCount -1, combineType Overlying, combineNumber 20, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#80\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Downybrinny](../kibo/Downybrinny.md) — fixed trait
