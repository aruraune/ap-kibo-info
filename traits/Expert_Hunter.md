# Expert Hunter

[← traits](README.md)

## Expert Hunter

id `5101305` · JP 熟練ハンター · internal 资深猎手

Increases this Kibo's ATK by 15% when attacking a Broken enemy.

> Increases this Kibo's ATK by 15% when attacking a Broken enemy.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bad Temper — When attacking a Break enemy, attack increases by 30%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 15% |

  <details><summary>raw data</summary>

  element `510130501` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1500\|2#0`

  </details>

## Kibo with this trait

- [Airo](../kibo/Airo.md) — fixed trait
- [Giganshaula](../kibo/Giganshaula.md) — fixed trait
- [Trimanda](../kibo/Trimanda.md) — fixed trait
