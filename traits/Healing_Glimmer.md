# Healing Glimmer

[← traits](README.md)

## Healing Glimmer

id `5101403` · JP 癒しの微光 · internal 治愈微光

After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

> After using a Kibo Special Skill, restores HP equal to 27% of this Kibo's ATK to all allies.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510140302` | Damage | 恢复全队20%自身攻击力的生命值 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2700\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Fiar](../kibo/Fiar.md) — fixed trait
- [Picarin](../kibo/Picarin.md) — fixed trait
- [Speekle](../kibo/Speekle.md) — fixed trait
