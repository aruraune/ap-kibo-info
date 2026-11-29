# Assertive III

[← factors](README.md)

JP 強気・卓越 · id `533081` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Assertive III

id `533081` · JP 強気・卓越 · internal 强势·卓越

Increases this Kibo's ATK by 6% and CRIT DMG by 17.5%.

> Increases this Kibo's ATK by 6% and CRIT DMG by 17.5%.

**Stat bonus**

- **CRI_DMG +1750** (暴击伤害) — `skillsub_attrup` `8#1750`
- **PER_ATK +6%** (攻击_百分比) — `skillsub_attrup` `1001#600`

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attack & Crit Boost III — Crit DMG +15%, ATK +1.5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1.5% |

  <details><summary>raw data</summary>

  element `533081001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

