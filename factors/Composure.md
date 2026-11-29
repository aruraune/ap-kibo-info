# Composure

[← factors](README.md)

JP 冷静沈着 · id `533814` · rarity 6 · type Damage Boost

## Composure

id `533814` · JP 冷静沈着 · internal 沉稳扎实

Reduces this Kibo's Kibo Special Skill DMG by 7.5% and increases Break Efficiency by 250%.

> Reduces this Kibo's Kibo Special Skill DMG by 7.5% and increases Break Efficiency by 250%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Skill Damage -5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -500 |

  <details><summary>raw data</summary>

  element `533814001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-500\|2#0`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Break Efficiency +10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 1000 |

  <details><summary>raw data</summary>

  element `533814002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0`

  </details>

