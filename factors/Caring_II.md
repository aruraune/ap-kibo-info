# Caring II

[← factors](README.md)

JP 慈愛・優良 · id `532087` · rarity 4 · type Survivability

Mutates into: [Caring III](Caring_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Caring II

id `532087` · JP 慈愛・優良 · internal 温柔·优良

When this Kibo heals with its Kibo Special Skill, increases its Healing Bonus by 15%.

> When this Kibo heals with its Kibo Special Skill, increases its Healing Bonus by 15%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal - Overflow II — When a skill heals, additionally heal for 1.15x% of the healing effect*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `532087001`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532087002` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **SHOOT_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal - Overflow II — When a skill heals, additionally apply 1.15x% healing effect;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 1500 |

  <details><summary>raw data</summary>

  element `532087001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1500\|2#0`

  </details>

## Kibo that list it

- [Fiar](../kibo/Fiar.md) — innate factor pool
- [Picarin](../kibo/Picarin.md) — innate factor pool
- [Popoty](../kibo/Popoty.md) — innate factor pool
- [Speekle](../kibo/Speekle.md) — innate factor pool
- [Trango](../kibo/Trango.md) — innate factor pool
- [Whoappo](../kibo/Whoappo.md) — innate factor pool
