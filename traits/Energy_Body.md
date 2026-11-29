# Energy Body

[← traits](README.md)

## Energy Body

id `5101302` · JP エネルギー体 · internal 能量体

Increases this Kibo's and partner Energy recovery rate by 12%.

> Increases this Kibo's and partner Energy recovery rate by 12%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **SPGETUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Energy recovery boost of self and partner character increased by 12%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1200 |

  <details><summary>raw data</summary>

  element `510130201` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1200\|2#0`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Trigger*
  - then applies element `510130201`
  - then applies element `510130201`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510130202` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

## Kibo with this trait

- [Fifi](../kibo/Fifi.md) — fixed trait
- [Firel](../kibo/Firel.md) — fixed trait
- [Frozest](../kibo/Frozest.md) — fixed trait
- [Icel](../kibo/Icel.md) — fixed trait
- [Icy](../kibo/Icy.md) — fixed trait
- [Ignest](../kibo/Ignest.md) — fixed trait
- [Tempest](../kibo/Tempest.md) — fixed trait
- [Thundel](../kibo/Thundel.md) — fixed trait
- [Thundy](../kibo/Thundy.md) — fixed trait
- [Vindest](../kibo/Vindest.md) — fixed trait
- [Voltest](../kibo/Voltest.md) — fixed trait
- [Windel](../kibo/Windel.md) — fixed trait
- [Windy](../kibo/Windy.md) — fixed trait
- [Woodel](../kibo/Woodel.md) — fixed trait
- [Woody](../kibo/Woody.md) — fixed trait
