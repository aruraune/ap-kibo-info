# Quick Charge

[← traits](README.md)

## Quick Charge

id `5101620` · JP クイックチャージ · internal 快速充电

When gaining a Lightning Mark, increases this Kibo's CRIT Rate by 2.4% (max 3 stacks, lasts 20s).

> When gaining a Lightning Mark, increases this Kibo's CRIT Rate by 2.4% (max 3 stacks, lasts 20s).

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fast Charge - main buff*
  - condition 13 with param 250
  - then applies element `510162002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510162003` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Crit rate increased by 10%, lasts 20s, stacks up to 3 times.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 20 s | 240 |

  <details><summary>raw data</summary>

  element `510162002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 3, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- `510162001`: no config asset
## Kibo with this trait

- [Electrocutter](../kibo/Electrocutter.md) — fixed trait
