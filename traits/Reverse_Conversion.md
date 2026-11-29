# Reverse Conversion

[← traits](README.md)

## Reverse Conversion

id `5101314` · JP 逆変換 · internal 逆向转化

Taking damage over time increases this Kibo's ATK by 10% for 15s.

> Taking damage over time increases this Kibo's ATK by 10% for 15s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mysterious Space trigger*
  - condition 8 with param 312
  - then applies element `510131401`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510131402` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Mystic Space — When gaining a Debuff, Attack increases by 20% for 15s.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 10% |

  <details><summary>raw data</summary>

  element `510131401` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0`

  </details>

## Kibo with this trait

- [Mimic](../kibo/Mimic.md) — fixed trait
