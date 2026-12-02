# Cheerleader I

[← factors](README.md)

JP 応援上手・普通 · id `532083` · rarity 3 · type Damage Boost

Mutates into: [Cheerleader II](Cheerleader_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Cheerleader I

id `532083` · JP 応援上手・普通 · internal 啦啦队·普通

After this Kibo uses its Kibo Special Skill, increases all allies' EX Power by 3% and EX CRIT Rate by 2% for 10s. Does not stack.

> After this Kibo uses its Kibo Special Skill, increases all allies' EX Power by 3% and EX CRIT Rate by 2% for 10s. Does not stack.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Support - Transcend I — After using a skill, whole team's Overlimit Intensity +3%, Overlimit Crit +2%, lasts 10s, does not stack*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `532083002`: **MASTERY +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): All-team overlimit intensity increased by 3%, lasting 10s*
  - then applies element `532083003`: **MASTERY_INC flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): All-team overlimit crit increased by 2%, lasting 10s*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532083001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All-team overlimit intensity increased by 3%, lasting 10s*

  duration: 10 s · amount: 3%

  <details><summary>raw data</summary>

  element `532083002` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#300\|2#0`

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All-team overlimit crit increased by 2%, lasting 10s*

  duration: 10 s · amount: 200

  <details><summary>raw data</summary>

  element `532083003` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, attributeID MASTERY_INC, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#200\|2#0`

  </details>

## Kibo that list it

- [Almaro](../kibo/Almaro.md) — innate factor pool
- [Browdy](../kibo/Browdy.md) — innate factor pool
- [Cheeky](../kibo/Cheeky.md) — innate factor pool
- [Cheshabat](../kibo/Cheshabat.md) — innate factor pool
- [Drogeco](../kibo/Drogeco.md) — innate factor pool
- [Folrog](../kibo/Folrog.md) — innate factor pool
- [Froglee](../kibo/Froglee.md) — innate factor pool
- [Frogremi](../kibo/Frogremi.md) — innate factor pool
- [Grago](../kibo/Grago.md) — innate factor pool
- [Magmalos](../kibo/Magmalos.md) — innate factor pool
- [Notepole](../kibo/Notepole.md) — innate factor pool
- [Sapphiras](../kibo/Sapphiras.md) — innate factor pool
- [Titterbat](../kibo/Titterbat.md) — innate factor pool
