# Great Fortune

[← factors](README.md)

JP 強運 · id `536006` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Great Fortune

id `536006` · JP 強運 · internal 好运常在

Increases all allies' CRIT DMG by 30%. Does not stack.

> Increases all allies' CRIT DMG by 30%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Units on field: CRIT DMG increased by 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 3000 |

  <details><summary>raw data</summary>

  element `536006002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3000\|2#0`

  </details>

