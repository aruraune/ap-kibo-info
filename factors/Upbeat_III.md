# Upbeat III

[← factors](README.md)

JP 明朗・卓越 · id `532082` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Upbeat III

id `532082` · JP 明朗・卓越 · internal 开朗·卓越

Increases all allies' ATK by 2%, CRIT Rate by 2%, and CRIT DMG by 3%.

> Increases all allies' ATK by 2%, CRIT Rate by 2%, and CRIT DMG by 3%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Support - Pursuit Break II — All-team ATK +2%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 2% |

  <details><summary>raw data</summary>

  element `532082001` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Coexist, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#200\|2#0`

  </details>

- **CRI flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Support - Pursuit Break II — All-team ATK crit +2%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 200 |

  <details><summary>raw data</summary>

  element `532082002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Coexist, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#200\|2#0`

  </details>

- **CRI_DMG flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): Support - Pursuit Break II — All-team crit DMG +3%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 300 |

  <details><summary>raw data</summary>

  element `532082003` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Coexist, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#300\|2#0`

  </details>

## Kibo that list it

- [Flattail](../kibo/Flattail.md) — innate factor pool
- [Fulief](../kibo/Fulief.md) — innate factor pool
- [Fumo](../kibo/Fumo.md) — innate factor pool
- [Furnefi](../kibo/Furnefi.md) — innate factor pool
- [Gadori](../kibo/Gadori.md) — innate factor pool
- [Gayak](../kibo/Gayak.md) — innate factor pool
- [Kinoka](../kibo/Kinoka.md) — innate factor pool
- [Kronek](../kibo/Kronek.md) — innate factor pool
- [Larappo](../kibo/Larappo.md) — innate factor pool
- [Larati](../kibo/Larati.md) — innate factor pool
- [Leafo](../kibo/Leafo.md) — innate factor pool
- [Melomey](../kibo/Melomey.md) — innate factor pool
- [Radiva](../kibo/Radiva.md) — innate factor pool
- [Rafau](../kibo/Rafau.md) — innate factor pool
- [Reemo](../kibo/Reemo.md) — innate factor pool
- [Rulief](../kibo/Rulief.md) — innate factor pool
- [Rulnefi](../kibo/Rulnefi.md) — innate factor pool
- [Sapitz](../kibo/Sapitz.md) — innate factor pool
