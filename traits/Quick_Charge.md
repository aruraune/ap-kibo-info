# Quick Charge

[← traits](README.md)

## Quick Charge

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101620` · JP クイックチャージ · internal 快速充电

When gaining a Lightning Mark, increases this Kibo's CRIT Rate by 2.4% (max 3 stacks, lasts 20s).

> When gaining a Lightning Mark, increases this Kibo's CRIT Rate by 2.4% (max 3 stacks, lasts 20s).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fast Charge - main buff*
  - condition 13 with param 250
  - then applies element `510162002`: **CRI flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Crit rate increased by 10%, lasts 20s, stacks up to 3 times.*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510162003` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Crit rate increased by 10%, lasts 20s, stacks up to 3 times.*

  duration: 20 s · amount: 240

  <details><summary>raw data</summary>

  element `510162002` (ConfigTChangePropertyElementParams) · maxCount -1, time 20000, combineType Overlying, combineNumber 3, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- `510162001`: no config asset
## Kibo with this trait

- [Electrocutter](../kibo/Electrocutter.md) — fixed trait
