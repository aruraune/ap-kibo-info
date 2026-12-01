# Plant Toxin

[← traits](README.md)

## Plant Toxin

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101515` · JP 植物の毒素 · internal 植物毒素

When dealing Wood DMG, has a 15% chance to inflict "Poison" on enemies (max 9 stacks, lasts 30s). Deals DMG equal to 0.4% of this Kibo's ATK every 1s. This DMG has 100% DEF Penetration.

> When dealing Wood DMG, has a 15% chance to inflict "Poison" on enemies (max 9 stacks, lasts 30s). Deals DMG equal to 0.4% of this Kibo's ATK every 1s. This DMG has 100% DEF Penetration.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Plant Toxin — When dealing Wood-attribute damage, 15% chance to apply Poison*
  - condition 8 with param 34
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>8500,1,0)` = **14.99%** chance
  - then applies element `14001`: **Dot Damage** · re-apply: stack (叠加) — *Developer note (machine-translated): DoT Damage Generic Poison*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510151501` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Dot Damage** · re-apply: stack (叠加)
  *Developer note (machine-translated): DoT Damage Generic Poison*

  duration: 30 s · damage per tick: `target.ELEMENT_LAYERS[14001]*source.ATK[0]*40/10000`
  ticks every 1 s

  <details><summary>raw data</summary>

  element `14001` (ConfigTDotDamageElementParams) · maxCount -1, dotTimeType LoopTimeEvent, timeInterval 1000, time 30000, combineType Overlying, combineNumber 9, snapshot True, exitBattleClear True, elementType DotDamageElement

  damage per tick: formula 116 `target.ELEMENT_LAYERS[H]*source.ATK[0]*I/10000`

  </details>

## Kibo with this trait

- [Garlicbird](../kibo/Garlicbird.md) — fixed trait
- [Garlicfluff](../kibo/Garlicfluff.md) — fixed trait
