# Earnest I

[← factors](README.md)

JP 真摯・普通 · id `533100` · rarity 3 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Earnest I

id `533100` · JP 真摯・普通 · internal 认真·普通

Increases this Kibo's EX CRIT Rate by 2.5% and ATK by 3.6%.

> Increases this Kibo's EX CRIT Rate by 2.5% and ATK by 3.6%.

**Stat bonus**

- **MASTERY_INC +250** (超限会心率) — `skillsub_attrup` `231#250`
- **PER_ATK +3.6%** (攻击_百分比) — `skillsub_attrup` `1001#360`

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **MASTERY_INC set to** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Tuning ATK Boost I — Tuning Sync +10%, ATK +3%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | none | 0.15 |

  <details><summary>raw data</summary>

  element `533100001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID MASTERY_INC, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

