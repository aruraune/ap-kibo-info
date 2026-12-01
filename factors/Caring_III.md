# Caring III

[← factors](README.md)

JP 慈愛・卓越 · id `532088` · rarity 5 · type Survivability

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Caring III

id `532088` · JP 慈愛・卓越 · internal 温柔·卓越

When this Kibo heals with its Kibo Special Skill, increases its Healing Bonus by 20%.

> When this Kibo heals with its Kibo Special Skill, increases its Healing Bonus by 20%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal - Overflow III — When a skill heals, additionally heal for 1.2x% of the healing effect*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `532088001`: **SHOOT_HEALUP flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Heal - Overflow III — [Class Factor] When a skill heals, additionally apply 1.2x% healing effect;*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532088002` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **SHOOT_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal - Overflow III — [Class Factor] When a skill heals, additionally apply 1.2x% healing effect;*

  duration: 16 s · amount: 2000

  <details><summary>raw data</summary>

  element `532088001` (ConfigTChangePropertyElementParams) · maxCount -1, time 16000, combineType Cover, combineNumber 6, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0`

  </details>

## Kibo that list it

- [Fiar](../kibo/Fiar.md) — innate factor pool
- [Picarin](../kibo/Picarin.md) — innate factor pool
- [Popoty](../kibo/Popoty.md) — innate factor pool
- [Speekle](../kibo/Speekle.md) — innate factor pool
- [Trango](../kibo/Trango.md) — innate factor pool
- [Whoappo](../kibo/Whoappo.md) — innate factor pool
