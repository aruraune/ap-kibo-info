# Gift for Water

[← traits](README.md)

## Gift for Water

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101512` · JP 水を操る才能 · internal 驭水天赋

Gaining Water Mark increases this Kibo's ATK by 1% and Break Efficiency by 3% for 16s. Max 5 stacks.

> Gaining Water Mark increases this Kibo's ATK by 1% and Break Efficiency by 3% for 16s. Max 5 stacks.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): For each Water mark, ATK and break increase by 10%*
  - condition 13 with param 850
  - then applies element `510151202`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): ATK up 10%*
  - then applies element `510151203`: **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加) — *Developer note (machine-translated): Break efficiency up 10%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510151201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): ATK up 10%*

  duration: 16 s · amount: 1%

  <details><summary>raw data</summary>

  element `510151202` (ConfigTChangePropertyElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 5, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Break efficiency up 10%*

  duration: 16 s · amount: 300

  <details><summary>raw data</summary>

  element `510151203` (ConfigTChangePropertyElementParams) · maxCount -1, time 16000, combineType Overlying, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

## Kibo with this trait

- [Beaflow](../kibo/Beaflow.md) — fixed trait
- [Beaver](../kibo/Beaver.md) — fixed trait
- [Master Beaver](../kibo/Master_Beaver.md) — fixed trait
