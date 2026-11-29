# Chaos Nebula

[← traits](README.md)

## Chaos Nebula

id `5101604` · JP カオスネビュラ · internal 混沌星云

After using a Kibo Special Skill, has a 20% chance to inflict a random effect from "Poison", "Laceration", "Freeze", and "Paralysis".

> After using a Kibo Special Skill, has a 20% chance to inflict a random effect from "Poison", "Laceration", "Freeze", and "Paralysis".

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510160401` | Trigger | 混沌星云 (释放特技后，有20%概率随机施加中毒、燃烧、流血、冰冻、麻痹效果中的1个。) | n/a | maxCount -1, combineType Cover, elementType TriggerElement | `1#0\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Nebulion](../kibo/Nebulion.md) — fixed trait
