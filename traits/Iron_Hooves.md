# Iron Hooves

[← traits](README.md)

## Iron Hooves

id `5101218` · JP 鉄の蹄 · internal 铁蹄

Scoring a critical hit increases Break Efficiency by 30% for 5s.

> Scoring a critical hit increases Break Efficiency by 30% for 5s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Iron Hoof — On crit, own toughness-break efficiency increases by 30%, lasting 5s;*
  - then applies element `510121802`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510121801` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Own toughness-break efficiency increased by 30% for 5s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 5 s | 3000 |

  <details><summary>raw data</summary>

  element `510121802` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3000\|2#0`

  </details>

## Kibo with this trait

- [Heavylo](../kibo/Heavylo.md) — fixed trait
- [Ponylo](../kibo/Ponylo.md) — fixed trait
