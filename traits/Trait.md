# Trait

[← traits](README.md)

## Trait

id `51020042` · JP 特性 · internal 重锤

Deals more DMG to enemies under crowd control. Continuously restores this Kibo's Energy while off-field.

> Deals 40% more DMG to enemies under crowd control. While off-field, restores 25 own Energy per second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510200422` | ChangeProperty | 【擂台】角斗蜥-压制 (对处于控制状态下的敌人造成伤害增加38%) | -0.001 s | combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#4000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Kibo with this trait

- [Airo](../kibo/Airo.md) — Arena trait
- [Giganshaula](../kibo/Giganshaula.md) — Arena trait
- [Trimanda](../kibo/Trimanda.md) — Arena trait
