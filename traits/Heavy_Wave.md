# Heavy Wave

[← traits](README.md)

## Heavy Wave

id `5101607` · JP 重波 · internal 层浪

Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

> Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Rippling Waves — Each time damage is dealt, increases the whole team's Water and Ice DMG by 0.25%, up to 25%.*
  - then applies element `510160702`
  - then applies element `510160702`
  - then applies element `510160703`
  - then applies element `510160703`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510160701` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Water-attribute allies' damage increased — 0.7%, max 7%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 5 s | 70 |

  <details><summary>raw data</summary>

  element `510160702` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#70\|2#0`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Light-attribute allies' damage increased — 0.7%, max 7%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 5 s | 70 |

  <details><summary>raw data</summary>

  element `510160703` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID SHOOT_DMGUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#70\|2#0`

  </details>

## Kibo with this trait

- [Amalteia](../kibo/Amalteia.md) — fixed trait
