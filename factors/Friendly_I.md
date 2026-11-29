# Friendly I

[← factors](README.md)

JP 友好・普通 · id `533073` · rarity 3 · type Survivability

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Friendly I

id `533073` · JP 友好・普通 · internal 友好·普通

Increases this Kibo's Healing Bonus by 10%.

> Increases this Kibo's Healing Bonus by 10%.

**Stat bonus**

- **SHOOT_HEALUP +1000** (治疗加成) — `skillsub_attrup` `23#1000`

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **SHOOT_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Healing Bonus I — Healing Bonus +5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 500 |

  <details><summary>raw data</summary>

  element `533073001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

