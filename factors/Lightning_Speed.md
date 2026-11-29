# Lightning Speed

[← factors](README.md)

JP 電光石火 · id `533816` · rarity 6 · type Special Effects

## Lightning Speed

id `533816` · JP 電光石火 · internal 雷厉风行

Increases this Kibo's ATK by 9% and Skill Cooldown Efficiency by 10%.

> Increases this Kibo's ATK by 9% and Skill Cooldown Efficiency by 10%.

**Stat bonus**

- **PER_ATK +9%** (攻击_百分比) — `skillsub_attrup` `1001#900`

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **CD_SKILL +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attack +5%, Cooldown Reduction +5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -10% |

  <details><summary>raw data</summary>

  element `533816001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID CD_SKILL, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

