# Charge Crystal

[← traits](README.md)

## Charge Crystal

id `5101304` · JP チャージ結晶 · internal 蓄能结晶

Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

> Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510130402` | ChangeProperty | 提高2.5%超限会心强度，最多提高25% | 30 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#130\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Cobaltag](../kibo/Cobaltag.md) — fixed trait
- [Crimzol](../kibo/Crimzol.md) — fixed trait
- [Rubeetle](../kibo/Rubeetle.md) — fixed trait
- [Rubitz](../kibo/Rubitz.md) — fixed trait
- [Sapitz](../kibo/Sapitz.md) — fixed trait
- [Sapphiras](../kibo/Sapphiras.md) — fixed trait
