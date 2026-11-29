# Assertive II

[← factors](README.md)

JP 強気・優良 · id `533080` · rarity 4 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Assertive II

id `533080` · JP 強気・優良 · internal 强势·优良

Increases this Kibo's ATK by 4.5% and CRIT DMG by 13.2%.

> Increases this Kibo's ATK by 4.5% and CRIT DMG by 13.2%.

**Stat bonus**

- **CRI_DMG +1320** (暴击伤害) — `skillsub_attrup` `8#1320`
- **PER_ATK +4.5%** (攻击_百分比) — `skillsub_attrup` `1001#450`

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attack & Crit Boost II — Crit DMG +10%, ATK +1%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 1% |

  <details><summary>raw data</summary>

  element `533080001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

