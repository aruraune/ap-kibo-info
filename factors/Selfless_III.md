# Selfless III

[← factors](README.md)

JP 無私・卓越 · id `532067` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Selfless III

id `532067` · JP 無私・卓越 · internal 无私·卓越

Reduces this Kibo's CRIT Rate and EX CRIT Rate by 2% and increases all allies' Break Efficiency by 6%.

> Reduces this Kibo's CRIT Rate and EX CRIT Rate by 2% and increases all allies' Break Efficiency by 6%.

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
  *Developer note (machine-translated): All team break efficiency +10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 600 |

  <details><summary>raw data</summary>

  element `532067001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Coexist, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#600\|2#0`

  </details>

## Kibo that list it

- [Bluda](../kibo/Bluda.md) — innate factor pool
- [Blue Signa](../kibo/Blue_Signa.md) — innate factor pool
- [Chofuko](../kibo/Chofuko.md) — innate factor pool
- [Chonoko](../kibo/Chonoko.md) — innate factor pool
- [Garlicbird](../kibo/Garlicbird.md) — innate factor pool
- [Garlicfluff](../kibo/Garlicfluff.md) — innate factor pool
- [Yellow Albi](../kibo/Yellow_Albi.md) — innate factor pool
- [Yellowda](../kibo/Yellowda.md) — innate factor pool
