# Photosynthetic Leaves

[← traits](README.md)

## Photosynthetic Leaves

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101401` · JP 光合成の葉 · internal 光合叶片

Increases this Kibo's ATK and DEF by 0.6% every 1s, up to 24%. This bonus ends when leaving the field.

> Increases this Kibo's ATK and DEF by 0.6% every 1s, up to 24%. This bonus ends when leaving the field.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Photosynthesis — Increases ATK and DEF by 0.25% per second, up to 100%, removed when leaving the field.*
  - condition 8 with param 2
  - then applies element `510140101`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Photosynthesis — Increase ATK by 0.25% per second, up to 100%*
  - then applies element `510140103`: **DEF +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Photosynthesis — Increase DEF by 0.25% per second, up to 100%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510140102` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Photosynthesis — Increase ATK by 0.25% per second, up to 100%*

  duration: -1 (as stored) · amount: 0.6%

  <details><summary>raw data</summary>

  element `510140101` (ConfigTChangePropertyElementParams) · maxCount -1, time -1, combineType Overlying, combineNumber 40, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#60\|2#0`

  </details>

- **DEF +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Photosynthesis — Increase DEF by 0.25% per second, up to 100%*

  duration: -1 (as stored) · amount: 0.6%

  <details><summary>raw data</summary>

  element `510140103` (ConfigTChangePropertyElementParams) · maxCount -1, time -1, combineType Overlying, combineNumber 40, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#60\|2#0`

  </details>

## Kibo with this trait

- [Krisha](../kibo/Krisha.md) — fixed trait
- [Tsumo](../kibo/Tsumo.md) — fixed trait
- [Tsurnefi](../kibo/Tsurnefi.md) — fixed trait
- [Wood Petals](../kibo/Wood_Petals.md) — fixed trait
