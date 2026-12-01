# Efficient I

[← factors](README.md)

JP 手際・普通 · id `532056` · rarity 3 · type Damage Boost

Mutates into: [Efficient II](Efficient_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Efficient I

id `532056` · JP 手際・普通 · internal 利落·普通

At the start of battle, increases this Kibo's ATK and DEF by 5% each for 15s.

> At the start of battle, increases this Kibo's ATK and DEF by 5% each for 15s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Break-Rend I — [Class Factor] Within 15s of battle start, toughness-break efficiency +10%*
  - then applies element `532056003`: **DEF +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Within 15s of battle start, DEF increases by 5%*
  - then applies element `532056002`: **ATK +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Within 15s of battle start, ATK increases by 5%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532056001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Within 15s of battle start, DEF increases by 5%*

  duration: 15 s · amount: 5%

  <details><summary>raw data</summary>

  element `532056003` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Cover, combineNumber 5, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#500\|7#10000`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Within 15s of battle start, ATK increases by 5%*

  duration: 15 s · amount: 5%

  <details><summary>raw data</summary>

  element `532056002` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Cover, combineNumber 5, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#500\|2#0`

  </details>

## Kibo that list it

- [Bluda](../kibo/Bluda.md) — innate factor pool
- [Blue Signa](../kibo/Blue_Signa.md) — innate factor pool
- [Chofuko](../kibo/Chofuko.md) — innate factor pool
- [Chonoko](../kibo/Chonoko.md) — innate factor pool
- [Fireraga](../kibo/Fireraga.md) — innate factor pool
- [Flame Raga](../kibo/Flame_Raga.md) — innate factor pool
- [Garlicbird](../kibo/Garlicbird.md) — innate factor pool
- [Garlicfluff](../kibo/Garlicfluff.md) — innate factor pool
- [Yellow Albi](../kibo/Yellow_Albi.md) — innate factor pool
- [Yellowda](../kibo/Yellowda.md) — innate factor pool
