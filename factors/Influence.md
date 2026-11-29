# Influence

[← factors](README.md)

JP 影響力 · id `533805` · rarity 6 · type Damage Boost

## Influence

id `533805` · JP 影響力 · internal 影响力

Increases allied Kibo Skill Cooldown Efficiency by 10% and Kibo Special Skill DMG by 20%. Does not stack.

> Increases allied Kibo Skill Cooldown Efficiency by 10% and Kibo Special Skill DMG by 20%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CD_SKILL +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Whole team Kibo cooldown reduction +4.0%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -4% |

  <details><summary>raw data</summary>

  element `533805001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CD_SKILL, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-400\|2#0`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Whole team Kibo skill damage +3.0%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 300 |

  <details><summary>raw data</summary>

  element `533805002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#300\|2#0`

  </details>

