# Earnest II

[← factors](README.md)

JP 真摯・優良 · id `533101` · rarity 4 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Earnest II

id `533101` · JP 真摯・優良 · internal 认真·优良

Increases this Kibo's EX CRIT Rate by 3.7% and ATK by 5.4%.

> Increases this Kibo's EX CRIT Rate by 3.7% and ATK by 5.4%.

**Stat bonus**

- **MASTERY_INC +370** (超限会心率) — `skillsub_attrup` `231#370`
- **PER_ATK +5.4%** (攻击_百分比) — `skillsub_attrup` `1001#540`

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **MASTERY_INC set to** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning ATK Boost III — Tuning Sync +15%, ATK +7%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | none | 0.15 |

  <details><summary>raw data</summary>

  element `533101001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID MASTERY_INC, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

