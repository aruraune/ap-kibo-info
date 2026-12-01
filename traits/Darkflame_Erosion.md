# Darkflame Erosion

[← traits](README.md)

## Darkflame Erosion

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101609` · JP 闇炎の侵蝕 · internal 暗焰侵蚀

Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

> Each time it deals DMG, increases this Kibo's ATK by 0.5% and increases the Dark and Fire DMG enemies take by 0.4% for 10s. Max 10 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Darkflame Erosion — Attacks gradually increase own attack and reduce enemy dark/fire resistance*
  - then applies element `510160902`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Attack increased by 1%, stacks 10 times*
  - then applies element `510160903`: **DARK_DEFENSE flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Dark resistance reduced by 1%, stacks 10 times*
  - then applies element `510160904`: **FIRE_DEFENSE flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Fire resistance reduced by 1%, stacks 10 times*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510160901` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Attack increased by 1%, stacks 10 times*

  duration: 10 s · amount: 0.5%

  <details><summary>raw data</summary>

  element `510160902` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Overlying, combineNumber 10, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#50\|2#0`

  </details>

- **DARK_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Dark resistance reduced by 1%, stacks 10 times*

  duration: 10 s · amount: -40

  <details><summary>raw data</summary>

  element `510160903` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Overlying, combineNumber 10, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-40\|2#0`

  </details>

- **FIRE_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Fire resistance reduced by 1%, stacks 10 times*

  duration: 10 s · amount: -40

  <details><summary>raw data</summary>

  element `510160904` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Overlying, combineNumber 10, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-40\|2#0`

  </details>

## Kibo with this trait

- [Grinmask](../kibo/Grinmask.md) — fixed trait
- [Hellmask](../kibo/Hellmask.md) — fixed trait
- [Wrathmask](../kibo/Wrathmask.md) — fixed trait
