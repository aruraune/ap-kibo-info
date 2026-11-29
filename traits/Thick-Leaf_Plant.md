# Thick-Leaf Plant

[← traits](README.md)

## Thick-Leaf Plant

id `5101219` · JP 厚葉の植物 · internal 大叶植物

After using a Kibo Special Skill, recovers 14% of this Kibo's Max HP and increases ATK by 20% for 6s.

> After using a Kibo Special Skill, recovers 14% of this Kibo's Max HP and increases ATK by 20% for 6s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510121902` | ChangeProperty | 攻击提高20%，持续6秒； | 6 s | maxCount -1, combineType Cover, frequency 999999, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#2000\|2#0` |
| `510121903` | Damage | 恢复20%最大生命值 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Birdling](../kibo/Birdling.md) — fixed trait
- [Birdling](../kibo/Birdling_500297.md) — fixed trait
- [Cabbird](../kibo/Cabbird.md) — fixed trait
- [Cabbird](../kibo/Cabbird_500298.md) — fixed trait
