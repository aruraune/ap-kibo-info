# Rise of the Great Wolf

[← traits](README.md)

## Rise of the Great Wolf

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101639` · JP 大狼降臨 · internal 狼神降临

Increases this Kibo's DEF Penetration by 5%. When gaining an Ice Mark, increases ATK by 1% (max 6 stacks, lasts 40s).

> Increases this Kibo's DEF Penetration by 5%. When gaining an Ice Mark, increases ATK by 1% (max 6 stacks, lasts 40s).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wolf God Descent - main buff*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510163900` (ConfigTBuffElementParams) · time -1, combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wolf God Descent - trigger, when the team gains an ice mark*
  - condition 13 with param 350
  - then applies element `510163902`: **ATK +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Wolf God Descent - trigger effect - Attack +1%, lasts 40s, stacks up to 6*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510163901` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wolf God Descent - trigger effect - Attack +1%, lasts 40s, stacks up to 6*

  duration: 40 s · amount: 1%

  <details><summary>raw data</summary>

  element `510163902` (ConfigTChangePropertyElementParams) · maxCount -1, time 40000, combineType Overlying, combineNumber 6, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#100\|2#0`

  </details>

- **PERPIERCING flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wolf God Descent - normal effect — Defense penetration +30%*

  duration: -1 (as stored) · amount: 500

  <details><summary>raw data</summary>

  element `510163903` (ConfigTChangePropertyElementParams) · time -1, combineType Cover, combineNumber 1, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0`

  </details>

## Kibo with this trait

- [Great Wolf Ur](../kibo/Great_Wolf_Ur.md) — fixed trait
- [Great Wolf Ur](../kibo/Great_Wolf_Ur_501018.md) — fixed trait
