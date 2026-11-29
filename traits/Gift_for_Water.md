# Gift for Water

[← traits](README.md)

## Gift for Water

id `5101512` · JP 水を操る才能 · internal 驭水天赋

Gaining Water Mark increases this Kibo's ATK by 1% and Break Efficiency by 3% for 16s. Max 5 stacks.

> Gaining Water Mark increases this Kibo's ATK by 1% and Break Efficiency by 3% for 16s. Max 5 stacks.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): For each Water mark, ATK and break increase by 10%*
  - condition 13 with param 850
  - then applies element `510151202`
  - then applies element `510151203`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510151201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): ATK up 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1% |

  <details><summary>raw data</summary>

  element `510151202` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 5, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Break efficiency up 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 300 |

  <details><summary>raw data</summary>

  element `510151203` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

## Kibo with this trait

- [Billiver](../kibo/Billiver.md) — fixed trait
- [Mustiva](../kibo/Mustiva.md) — fixed trait
- [Waver](../kibo/Waver.md) — fixed trait
