# Moonlight

[← factors](README.md)

JP 月華 · id `536022` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Moonlight

id `536022` · JP 月華 · internal 月华

Increases all allies' Light DMG by 20%. Does not stack.

> Increases all allies' Light DMG by 20%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **LIGHT_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Holy Light Descends — Team Light damage +10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 1000 |

  <details><summary>raw data</summary>

  element `536022001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0`

  </details>

