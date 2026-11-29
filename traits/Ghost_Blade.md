# Ghost Blade

[← traits](README.md)

## Ghost Blade

id `5101616` · JP 幽剣 · internal 幽剑

Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

> Per 1 Mark, increases this Kibo's CRIT DMG by 2.2% (max 10 stacks).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510161602` | ChangeProperty | 幽剑 (每有1个印记，自身暴伤提高10%) | -0.001 s | maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#220` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Hellmask](../kibo/Hellmask.md) — fixed trait
