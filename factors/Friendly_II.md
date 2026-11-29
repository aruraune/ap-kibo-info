# Friendly II

[← factors](README.md)

JP 友好・優良 · id `533074` · rarity 4 · type Survivability

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Friendly II

id `533074` · JP 友好・優良 · internal 友好·优良

Increases this Kibo's Healing Bonus by 15%.

> Increases this Kibo's Healing Bonus by 15%.

**Stat bonus**

- **SHOOT_HEALUP +1500** (治疗加成) — `skillsub_attrup` `23#1500`

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **SHOOT_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Healing Bonus II — Healing Bonus +10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 0.1 |

  <details><summary>raw data</summary>

  element `533074001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

