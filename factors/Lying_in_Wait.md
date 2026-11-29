# Lying in Wait

[← factors](README.md)

JP 虎視眈々 · id `536019` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Lying in Wait

id `536019` · JP 虎視眈々 · internal 伺机而动

This Kibo deals 20% more DMG to enemies taking damage over time.

> This Kibo deals 20% more DMG to enemies taking damage over time.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Negative reap — Against units with negative effects, damage increases by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 2000 |

  <details><summary>raw data</summary>

  element `536019001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency 9999999, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0`

  </details>

## Kibo that list it

- [Batty](../kibo/Batty.md) — innate factor pool
- [Niybat](../kibo/Niybat.md) — innate factor pool
- [Shadiva](../kibo/Shadiva.md) — innate factor pool
- [Vespervamp](../kibo/Vespervamp.md) — innate factor pool
