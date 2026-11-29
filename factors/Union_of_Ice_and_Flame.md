# Union of Ice and Flame

[← factors](README.md)

JP 氷炎の融合 · id `536021` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Union of Ice and Flame

id `536021` · JP 氷炎の融合 · internal 冰火交融

While holding a Fire Mark, increases this Kibo's CRIT Rate by 7%. While holding an Ice Mark, increases this Kibo's ATK by 7%.

> While holding a Fire Mark, increases this Kibo's CRIT Rate by 7%. While holding an Ice Mark, increases this Kibo's ATK by 7%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Twin Blaze and Frost — When possessing Fire Tuning, crit increases by 5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 500 |

  <details><summary>raw data</summary>

  element `536021001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#500\|2#0`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Twin Blaze and Frost — When possessing Ice Tuning, ATK increases by 5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 5% |

  <details><summary>raw data</summary>

  element `536021002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#500\|2#0`

  </details>

