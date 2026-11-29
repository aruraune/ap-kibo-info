# Rise of the Great Wolf

[← traits](README.md)

## Rise of the Great Wolf

id `5101639` · JP 大狼降臨 · internal 狼神降临

Increases this Kibo's DEF Penetration by 5%. When gaining an Ice Mark, increases ATK by 1% (max 6 stacks, lasts 40s).

> Increases this Kibo's DEF Penetration by 5%. When gaining an Ice Mark, increases ATK by 1% (max 6 stacks, lasts 40s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510163902` | ChangeProperty | 狼神降临-触发器效果-攻击提高1%，持续40秒，最多累计6层 | 40 s | maxCount -1, combineType Overlying, combineNumber 6, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#100\|2#0` |
| `510163903` | ChangeProperty | 狼神降临-常态效果 (防御穿透提升30%) | -0.001 s | combineType Cover, combineNumber 1, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement | `1#500\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Great Wolf Ur](../kibo/Great_Wolf_Ur.md) — fixed trait
- [Great Wolf Ur](../kibo/Great_Wolf_Ur_501018.md) — fixed trait
