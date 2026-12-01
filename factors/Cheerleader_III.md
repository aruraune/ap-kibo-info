# Cheerleader III

[← factors](README.md)

JP 応援上手・卓越 · id `532085` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Cheerleader III

id `532085` · JP 応援上手・卓越 · internal 啦啦队·卓越

After this Kibo uses its Kibo Special Skill, increases all allies' EX Power by 5% and EX CRIT Rate by 6% for 10s. Does not stack.

> After this Kibo uses its Kibo Special Skill, increases all allies' EX Power by 5% and EX CRIT Rate by 6% for 10s. Does not stack.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Support - Transcend III — After using a skill, whole team's Overlimit Intensity +5%, Overlimit Crit +6%, lasts 10s, does not stack.*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `532085002`: **MASTERY +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): All-team overlimit intensity increased by 5%, lasting 10s, non-stackable.*
  - then applies element `532085003`: **MASTERY_INC flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): All-team overlimit crit increased by 6%, lasting 10s, non-stackable.*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532085001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All-team overlimit intensity increased by 5%, lasting 10s, non-stackable.*

  duration: 10 s · amount: 5%

  <details><summary>raw data</summary>

  element `532085002` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, combineNumber 3, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#500\|2#0`

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): All-team overlimit crit increased by 6%, lasting 10s, non-stackable.*

  duration: 10 s · amount: 600

  <details><summary>raw data</summary>

  element `532085003` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, combineNumber 3, attributeID MASTERY_INC, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#600\|2#0`

  </details>

## Kibo that list it

- [Almaro](../kibo/Almaro.md) — innate factor pool
- [Cheeky](../kibo/Cheeky.md) — innate factor pool
- [Cheshabat](../kibo/Cheshabat.md) — innate factor pool
- [Drogeco](../kibo/Drogeco.md) — innate factor pool
- [Folrog](../kibo/Folrog.md) — innate factor pool
- [Frogremi](../kibo/Frogremi.md) — innate factor pool
- [Frogure](../kibo/Frogure.md) — innate factor pool
- [Grago](../kibo/Grago.md) — innate factor pool
- [Magmalos](../kibo/Magmalos.md) — innate factor pool
- [Notepole](../kibo/Notepole.md) — innate factor pool
- [Titterbat](../kibo/Titterbat.md) — innate factor pool
