# Expert Hunter

[← traits](README.md)

## Expert Hunter

id `5101305` · JP 熟練ハンター · internal 资深猎手

Increases this Kibo's ATK by 15% when attacking a Broken enemy.

> Increases this Kibo's ATK by 15% when attacking a Broken enemy.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bad Temper — When attacking a Break enemy, attack increases by 30%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 15% |

  <details><summary>raw data</summary>

  element `510130501` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1500\|2#0`

  </details>

## Kibo with this trait

- [Airo](../kibo/Airo.md) — fixed trait
- [Giganshaula](../kibo/Giganshaula.md) — fixed trait
- [Trimanda](../kibo/Trimanda.md) — fixed trait
