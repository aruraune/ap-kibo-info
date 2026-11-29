# Charisma

[← factors](README.md)

JP カリスマ · id `533808` · rarity 6 · type Damage Boost

## Charisma

id `533808` · JP カリスマ · internal 领袖风范

Increases allied Kibo ATK by 9% and DMG Dealt by 12.5%. Does not stack.

> Increases allied Kibo ATK by 9% and DMG Dealt by 12.5%. Does not stack.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All-team Kibo ATK +1.4%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1.4% |

  <details><summary>raw data</summary>

  element `533808001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#140\|2#0`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All-team Kibo damage amplification +2.0%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 200 |

  <details><summary>raw data</summary>

  element `533808002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#200\|2#0`

  </details>

