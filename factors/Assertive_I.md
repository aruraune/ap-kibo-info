# Assertive I

[← factors](README.md)

JP 強気・普通 · id `533079` · rarity 3 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Assertive I

id `533079` · JP 強気・普通 · internal 强势·普通

Increases this Kibo's ATK by 3% and CRIT DMG by 8.8%.

> Increases this Kibo's ATK by 3% and CRIT DMG by 8.8%.

**Stat bonus**

- **CRI_DMG +880** (暴击伤害) — `skillsub_attrup` `8#880`
- **PER_ATK +3%** (攻击_百分比) — `skillsub_attrup` `1001#300`

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attack Crit Enhancement I — Crit DMG +5%, Attack +0.5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | none | 0.5% |

  <details><summary>raw data</summary>

  element `533079001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

