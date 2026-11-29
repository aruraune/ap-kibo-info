# Shining Eyes

[← traits](README.md)

## Shining Eyes

id `5101222` · JP 輝く瞳 · internal 辉瞳

Deals 14% more DMG to Dark enemies.

> Deals 14% more DMG to Dark enemies.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Radiant Eye — Damage to dark-attribute enemies increased by 20%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 1400 |

  <details><summary>raw data</summary>

  element `510122201` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, frequency 9999999, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1400\|2#0`

  </details>

## Kibo with this trait

- [Downybrinny](../kibo/Downybrinny.md) — fixed trait
