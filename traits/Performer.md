# Performer

[← traits](README.md)

## Performer

id `5101313` · JP 演奏家 · internal 演奏家

After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

> After using a Kibo Special Skill, increases ATK of all allies on-field by 2% (max 2 stacks, lasts 24s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510131302` | ChangeProperty | 友方单位附加攻击力上升10% | 24 s | maxCount -1, combineType Coexist, combineNumber 2, attributeID ATK, calculateType Percentage, checkType Away, exitBattleClear True, elementType ChangePropertyElement | `1#200\|2#0` |
| `510131303` | ? | (no config asset) |  |  | `1#-1000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Frogremi](../kibo/Frogremi.md) — fixed trait
- [Frogure](../kibo/Frogure.md) — fixed trait
- [Piad](../kibo/Piad.md) — fixed trait
