# Wind Pressure

[← traits](README.md)

## Wind Pressure

id `5101322` · JP 風圧 · internal 风压

After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

> After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Wind Pressure — After using a skill, self and partner gain small Wind attribute damage increase.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510132202`
  - then applies element `510132202`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510132201` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **WIND_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Self and partner gain minor Wind damage increase for 8s;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | 900 |

  <details><summary>raw data</summary>

  element `510132202` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#900\|2#0`

  </details>

## Kibo with this trait

- [Heidi](../kibo/Heidi.md) — fixed trait
- [Mokyun](../kibo/Mokyun.md) — fixed trait
- [Wingriff](../kibo/Wingriff.md) — fixed trait
