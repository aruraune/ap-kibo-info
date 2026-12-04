# Trait

[← traits](README.md)

## Trait

<img src="../img/skill/tex_icon_skill_199001_04_0.png" width="48" alt="">

id `51020068` · JP 特性 · internal 星鳍

Increases this Kibo's ATK each time it deals DMG to an enemy. Can stack.

> Each time it deals DMG to an enemy, increases this Kibo's ATK by 5%. Each stack lasts 3s. Max 8 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Star Ray passive - apply trigger to self*
  - then applies element `510200681`: **ATK +%** · re-apply: coexist (共存) — *Developer note (machine-translated): Hitting an enemy increases attack — Attack increased by 3%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510200682` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Hitting an enemy increases attack — Attack increased by 3%*

  duration: 3 s · amount: 5%

  <details><summary>raw data</summary>

  element `510200681` (ConfigTChangePropertyElementParams) · time 3000, combineType Coexist, combineNumber 8, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#500\|2#0\|7#10000`

  </details>

## Kibo with this trait

- [Airay](../kibo/Airay.md) — Arena trait
- [Flyly](../kibo/Flyly.md) — Arena trait
- [Staray](../kibo/Staray.md) — Arena trait
