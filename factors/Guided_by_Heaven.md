# Guided by Heaven

[← factors](README.md)

JP 天の導き · id `536009` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Guided by Heaven

id `536009` · JP 天の導き · internal 应天而行

While a weather effect is active, increases this Kibo's ATK by 20%. This bonus ends when the weather effect ends.

> While a weather effect is active, increases this Kibo's ATK by 20%. This bonus ends when the weather effect ends.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Weather Control — While in any weather state, ATK increased by 20%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | none | 1% |

  <details><summary>raw data</summary>

  element `536009001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#100\|2#0`

  </details>

