# Trait

[← traits](README.md)

## Trait

id `51020042` · JP 特性 · internal 重锤

Deals more DMG to enemies under crowd control. Continuously restores this Kibo's Energy while off-field.

> Deals 40% more DMG to enemies under crowd control. While off-field, restores 25 own Energy per second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Gladiator Lizard - Suppression — Damage dealt to enemies in a controlled state increases by 38%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 4000 |

  <details><summary>raw data</summary>

  element `510200422` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#4000\|2#0\|7#10000`

  </details>

## Kibo with this trait

- [Airo](../kibo/Airo.md) — Arena trait
- [Giganshaula](../kibo/Giganshaula.md) — Arena trait
- [Trimanda](../kibo/Trimanda.md) — Arena trait
