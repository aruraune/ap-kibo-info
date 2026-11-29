# Rise of the Great Wolf

[← traits](README.md)

## Rise of the Great Wolf

id `5101639` · JP 大狼降臨 · internal 狼神降临

Increases this Kibo's DEF Penetration by 5%. When gaining an Ice Mark, increases ATK by 1% (max 6 stacks, lasts 40s).

> Increases this Kibo's DEF Penetration by 5%. When gaining an Ice Mark, increases ATK by 1% (max 6 stacks, lasts 40s).

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wolf God Descent - main buff*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510163900` (ConfigTBuffElementParams) · combineType Cover, combineNumber -1, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wolf God Descent - trigger, when the team gains an ice mark*
  - condition 13 with param 350
  - then applies element `510163902`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510163901` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Wolf God Descent - trigger effect - Attack +1%, lasts 40s, stacks up to 6*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 40 s | 1% |

  <details><summary>raw data</summary>

  element `510163902` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 6, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#100\|2#0`

  </details>

- **PERPIERCING flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wolf God Descent - normal effect — Defense penetration +30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `510163903` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0`

  </details>

## Kibo with this trait

- [Great Wolf Ur](../kibo/Great_Wolf_Ur.md) — fixed trait
- [Great Wolf Ur](../kibo/Great_Wolf_Ur_501018.md) — fixed trait
