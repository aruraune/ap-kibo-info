# Self-Cleansing

[← traits](README.md)

## Self-Cleansing

id `5101404` · JP 自浄 · internal 自清洁

Every 20s, removes 1 damage-over-time effect each from this Kibo and partner.

> Every 20s, removes 1 damage-over-time effect each from this Kibo and partner.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fluid creature — Every 20s, remove 1 negative effect from self and partner.*
  - then applies element `510140402`
  - then applies element `510140402`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510140401` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  Lv1: valueParam `1#0\|2#0`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dispel — Dispel all current Debuffs on self*

  | Lv | duration |
  |---|---|
  | 1 | 0.1 s |

  <details><summary>raw data</summary>

  element `510140402` (ConfigTImmuneElementParams) · maxCount -1, combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

## Kibo with this trait

- [Rainel](../kibo/Rainel.md) — fixed trait
- [Rainy](../kibo/Rainy.md) — fixed trait
- [Tidalest](../kibo/Tidalest.md) — fixed trait
