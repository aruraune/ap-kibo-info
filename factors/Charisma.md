# Charisma

[← factors](README.md)

JP カリスマ · id `533808` · rarity 6 · type Damage Boost

## Charisma

id `533808` · JP カリスマ · internal 领袖风范

Increases allied Kibo ATK by 9% and DMG Dealt by 12.5%. Does not stack.

> Increases allied Kibo ATK by 9% and DMG Dealt by 12.5%. Does not stack.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All-team Kibo ATK +1.4%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 1.4% |

  <details><summary>raw data</summary>

  element `533808001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#140\|2#0`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All-team Kibo damage amplification +2.0%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 200 |

  <details><summary>raw data</summary>

  element `533808002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#200\|2#0`

  </details>

