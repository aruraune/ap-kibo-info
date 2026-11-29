# Dragon Bloodline

[← traits](README.md)

## Dragon Bloodline

id `5101201` · JP 竜族の血脈 · internal 龙族血脉

Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

> Increases this Kibo's ATK and DEF by 4.7%, and HP by 4.7%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510120101` | ChangeProperty | 龙族血脉 (攻击与生命增加20%) | -0.001 s | maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#470\|2#0` |
| `510120102` | ChangeProperty | 龙族血脉 (攻击与生命增加20%) | -0.001 s | maxCount -1, combineType Cover, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement | `1#470\|2#0` |
| `510120103` | ChangeProperty | 龙族血脉 (防御增加20%) | -0.001 s | maxCount -1, combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#470\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Azudran](../kibo/Azudran.md) — fixed trait
- [Drablaze](../kibo/Drablaze.md) — fixed trait
- [Draforg](../kibo/Draforg.md) — fixed trait
- [Draphy](../kibo/Draphy.md) — fixed trait
- [Jadeion](../kibo/Jadeion.md) — fixed trait
- [Lazaduna](../kibo/Lazaduna.md) — fixed trait
- [Lazulin](../kibo/Lazulin.md) — fixed trait
