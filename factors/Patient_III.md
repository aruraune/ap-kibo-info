# Patient III

[← factors](README.md)

JP 忍耐・卓越 · id `532100` · rarity 5 · type Survivability

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Patient III

id `532100` · JP 忍耐・卓越 · internal 耐心·卓越

Each time this Kibo uses a Skill, increases its Healing Bonus by 5.3% for 10s. Max 5 stacks.

> Each time this Kibo uses a Skill, increases its Healing Bonus by 5.3% for 10s. Max 5 stacks.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal - Accumulated Healing III — Each time a skill is used, healing effect +10%, stacks 5 times, lasts 10s;*
  - condition 11 with param 13
  - then applies element `532100002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532100001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **SHOOT_HEALUP flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Each time a skill is used, healing effect +10%, stacks 5 times, lasts 10s;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 530 |

  <details><summary>raw data</summary>

  element `532100002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 5, attributeID SHOOT_HEALUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#530\|2#0`

  </details>

## Kibo that list it

- [Clodime](../kibo/Clodime.md) — innate factor pool
- [Mokyun](../kibo/Mokyun.md) — innate factor pool
