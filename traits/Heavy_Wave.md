# Heavy Wave

[← traits](README.md)

## Heavy Wave

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101607` · JP 重波 · internal 层浪

Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

> Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Rippling Waves — Each time damage is dealt, increases the whole team's Water and Ice DMG by 0.25%, up to 25%.*
  - then applies element `510160702`: **SHOOT_DMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Water-attribute allies' damage increased — 0.7%, max 7%*
  - then applies element `510160702`: **SHOOT_DMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Water-attribute allies' damage increased — 0.7%, max 7%*
  - then applies element `510160703`: **SHOOT_DMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Light-attribute allies' damage increased — 0.7%, max 7%*
  - then applies element `510160703`: **SHOOT_DMGUP flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Light-attribute allies' damage increased — 0.7%, max 7%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510160701` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water-attribute allies' damage increased — 0.7%, max 7%*

  duration: 5 s · amount: 70

  <details><summary>raw data</summary>

  element `510160702` (ConfigTChangePropertyElementParams) · maxCount -1, time 5000, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#70\|2#0`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Light-attribute allies' damage increased — 0.7%, max 7%*

  duration: 5 s · amount: 70

  <details><summary>raw data</summary>

  element `510160703` (ConfigTChangePropertyElementParams) · maxCount -1, time 5000, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#70\|2#0`

  </details>

## Kibo with this trait

- [Amalteia](../kibo/Amalteia.md) — fixed trait
