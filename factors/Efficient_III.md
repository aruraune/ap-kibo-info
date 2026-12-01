# Efficient III

[← factors](README.md)

JP 手際・卓越 · id `532058` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Efficient III

id `532058` · JP 手際・卓越 · internal 利落·卓越

At the start of battle, increases this Kibo's ATK and DEF by 10% each for 15s.

> At the start of battle, increases this Kibo's ATK and DEF by 10% each for 15s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Break-Rend III — [Class Factor] Within 15s of battle start, toughness-break efficiency +10%*
  - then applies element `532058003`: **ATK +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Within 15s of battle start, ATK increases by 10%*
  - then applies element `532058004`: **DEF +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Within 15s of battle start, DEF increases by 10%*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532058001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Within 15s of battle start, ATK increases by 10%*

  duration: 15 s · amount: 10%

  <details><summary>raw data</summary>

  element `532058003` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Cover, combineNumber 5, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|7#10000`

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Within 15s of battle start, DEF increases by 10%*

  duration: 15 s · amount: 10%

  <details><summary>raw data</summary>

  element `532058004` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Cover, combineNumber 1, attributeID DEF, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|7#10000`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Within 15s of battle start, Break Efficiency increases by 20%*

  duration: 15 s · amount: 6200

  <details><summary>raw data</summary>

  element `532058002` (ConfigTChangePropertyElementParams) · maxCount -1, time 15000, combineType Cover, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#6200\|2#0`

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
