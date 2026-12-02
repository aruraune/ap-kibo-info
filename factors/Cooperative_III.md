# Cooperative III

[← factors](README.md)

JP 協調・卓越 · id `532076` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Cooperative III

id `532076` · JP 協調・卓越 · internal 协调·卓越

After this Kibo uses its Kibo Special Skill, increases all allies' EX DMG by 4%, up to 12%, for 30s.

> After this Kibo uses its Kibo Special Skill, increases all allies' EX DMG by 4%, up to 12%, for 30s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Support - Limit Boost III — After using a skill, the whole team's overlimit damage increases by 2%, up to 6%*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `532076002`: **MASTERY +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Overlimit Damage increases by 2%, up to a maximum of 6%*
  - then applies element `532076002`: **MASTERY +%** · re-apply: stack (叠加) — *Developer note (machine-translated): Overlimit Damage increases by 2%, up to a maximum of 6%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532076001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **MASTERY +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): Overlimit Damage increases by 2%, up to a maximum of 6%*

  duration: 30 s · amount: 4%

  <details><summary>raw data</summary>

  element `532076002` (ConfigTChangePropertyElementParams) · maxCount -1, time 30000, combineType Overlying, combineNumber 3, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#400\|2#0`

  </details>

## Kibo that list it

- [Almaro](../kibo/Almaro.md) — innate factor pool
- [Cheeky](../kibo/Cheeky.md) — innate factor pool
- [Cheshabat](../kibo/Cheshabat.md) — innate factor pool
- [Drogeco](../kibo/Drogeco.md) — innate factor pool
- [Folrog](../kibo/Folrog.md) — innate factor pool
- [Froglee](../kibo/Froglee.md) — innate factor pool
- [Frogremi](../kibo/Frogremi.md) — innate factor pool
- [Grago](../kibo/Grago.md) — innate factor pool
- [Magmalos](../kibo/Magmalos.md) — innate factor pool
- [Notepole](../kibo/Notepole.md) — innate factor pool
- [Titterbat](../kibo/Titterbat.md) — innate factor pool
