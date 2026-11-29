# Gladiator

[← traits](README.md)

## Gladiator

id `5101614` · JP 剣闘士 · internal 角斗者

Increases this Kibo's ATK by 10% when dealing DMG to a boss.

> Increases this Kibo's ATK by 10% when dealing DMG to a boss.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510161401` | ChangeProperty | 对首领敌人，造成伤害时攻击提高10% | -0.001 s | maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#1000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Giganshaula](../kibo/Giganshaula.md) — fixed trait
