# Selfless II

[← factors](README.md)

JP 無私・優良 · id `532066` · rarity 4 · type Damage Boost

Mutates into: [Selfless III](Selfless_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Selfless II

id `532066` · JP 無私・優良 · internal 无私·优良

Reduces this Kibo's CRIT Rate and EX CRIT Rate by 2% and increases all allies' Break Efficiency by 4.5%.

> Reduces this Kibo's CRIT Rate and EX CRIT Rate by 2% and increases all allies' Break Efficiency by 4.5%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Crit rate -5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -200 |

  <details><summary>raw data</summary>

  element `532065001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 5, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **MASTERY_INC flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Overlimit crit -5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -200 |

  <details><summary>raw data</summary>

  element `532065002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 5, attributeID MASTERY_INC, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): All team break efficiency +7.5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 450 |

  <details><summary>raw data</summary>

  element `532066001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Coexist, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#450\|2#0`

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
