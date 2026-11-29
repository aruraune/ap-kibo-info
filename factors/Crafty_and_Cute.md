# Crafty and Cute

[← factors](README.md)

JP あざとかわいい · id `536005` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Crafty and Cute

id `536005` · JP あざとかわいい · internal 萌萌甜心

When this Kibo uses its Kibo Special Skill, increases its CRIT Rate by 3.8% for 30s. Max 5 stacks.

> When this Kibo uses its Kibo Special Skill, increases its CRIT Rate by 3.8% for 30s. Max 5 stacks.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Sweetheart Crit — When casting a Kibo skill, Crit increases by 1%, stacking up to 15 times;*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `536005002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `536005001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): When casting a Kibo skill, Crit increases by 1%, stacking up to 15 times;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 30 s | 380 |

  <details><summary>raw data</summary>

  element `536005002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 5, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#380\|2#0`

  </details>

## Kibo that list it

- [Velvet](../kibo/Velvet.md) — innate factor pool
