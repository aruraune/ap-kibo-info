# Darkflame Erosion

[← traits](README.md)

## Darkflame Erosion

id `5101609` · JP 闇炎の侵蝕 · internal 暗焰侵蚀

Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

> Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510160902` | ChangeProperty | 攻击增加1%，叠加10层 | 10 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#50\|2#0` |
| `510160903` | ChangeProperty | 暗抗降低1%，叠加10层 | 10 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-40\|2#0` |
| `510160904` | ChangeProperty | 火抗降低1%，叠加10层 | 10 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-40\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Grinmask](../kibo/Grinmask.md) — fixed trait
- [Hellmask](../kibo/Hellmask.md) — fixed trait
- [Wrathmask](../kibo/Wrathmask.md) — fixed trait
