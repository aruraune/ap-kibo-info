# Earnest III

[← factors](README.md)

JP 真摯・卓越 · id `533102` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Earnest III

id `533102` · JP 真摯・卓越 · internal 认真·卓越

Increases this Kibo's EX CRIT Rate by 5% and ATK by 7.2%.

> Increases this Kibo's EX CRIT Rate by 5% and ATK by 7.2%.

**Stat bonus**

- **MASTERY_INC +500** (超限会心率) — `skillsub_attrup` `231#500`
- **PER_ATK +7.2%** (攻击_百分比) — `skillsub_attrup` `1001#720`

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **MASTERY_INC set to** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning ATK Boost III — Tuning Sync +15%, ATK +7%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | none | 0.15 |

  <details><summary>raw data</summary>

  element `533102001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID MASTERY_INC, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

