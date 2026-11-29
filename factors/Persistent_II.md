# Persistent II

[← factors](README.md)

JP 粘り強い・優良 · id `532093` · rarity 4 · type Survivability

Mutates into: [Persistent III](Persistent_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Persistent II

id `532093` · JP 粘り強い・優良 · internal 坚韧·优良

Increases all allies' Healing Received by 2.5%.

> Increases all allies' Healing Received by 2.5%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **SUFFER_HEALUP flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): All allies' healing received increased by 2.5% — Purple*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 250 |

  <details><summary>raw data</summary>

  element `532093006` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 5, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage**
  *Developer note (machine-translated): Restore 2% max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2.5% of current Max HP of target |

  <details><summary>raw data</summary>

  element `532093003` (ConfigTDamageElementParams) · maxCount 1, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#250\|2#0`

  </details>

## Kibo that list it

- [Camereus](../kibo/Camereus.md) — innate factor pool
- [Graintarg](../kibo/Graintarg.md) — innate factor pool
- [Grainy](../kibo/Grainy.md) — innate factor pool
- [Grenard](../kibo/Grenard.md) — innate factor pool
- [Homiro](../kibo/Homiro.md) — innate factor pool
- [Kikugi](../kibo/Kikugi.md) — innate factor pool
- [Rainel](../kibo/Rainel.md) — innate factor pool
- [Rainy](../kibo/Rainy.md) — innate factor pool
- [Tidalest](../kibo/Tidalest.md) — innate factor pool
- [Tsulief](../kibo/Tsulief.md) — innate factor pool
- [Tsumo](../kibo/Tsumo.md) — innate factor pool
- [Tsurnefi](../kibo/Tsurnefi.md) — innate factor pool
- [Tweech](../kibo/Tweech.md) — innate factor pool
- [Vindest](../kibo/Vindest.md) — innate factor pool
- [Woodel](../kibo/Woodel.md) — innate factor pool
- [Woody](../kibo/Woody.md) — innate factor pool
