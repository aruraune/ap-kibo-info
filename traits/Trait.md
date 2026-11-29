# Trait

[← traits](README.md)

## Trait

id `51020042` · JP 特性 · internal 重锤

Deals more DMG to enemies under crowd control. Continuously restores this Kibo's Energy while off-field.

> Deals 40% more DMG to enemies under crowd control. While off-field, restores 25 own Energy per second.

**Effect elements** (from the battle config; formulas from `element_formula` with this level's values filled in: `valueParam` key *k* replaces formula letter A, B, … in position *k*)

- `510200422` **ChangeProperty** — 【擂台】角斗蜥-压制 (对处于控制状态下的敌人造成伤害增加38%) · combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement
  - amount: formula 5 `A`

  | Lv | duration | amount | valueParam |
  |---|---|---|---|
  | 1 | -0.001 s | `4000` | `1#4000\|2#0\|7#10000` |

## Kibo with this trait

- [Airo](../kibo/Airo.md) — Arena trait
- [Giganshaula](../kibo/Giganshaula.md) — Arena trait
- [Trimanda](../kibo/Trimanda.md) — Arena trait
