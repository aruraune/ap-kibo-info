# Wind Pressure

[← traits](README.md)

## Wind Pressure

id `5101322` · JP 風圧 · internal 风压

After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

> After using a Kibo Special Skill, increases Wind DMG dealt by this Kibo and partner by 9% for 8s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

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
