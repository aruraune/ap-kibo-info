# Heavy Wave

[← traits](README.md)

## Heavy Wave

id `5101607` · JP 重波 · internal 层浪

Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

> Each time it deals DMG, increases DMG dealt by Water and Light allies by 0.7% for 5s, up to 7%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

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
