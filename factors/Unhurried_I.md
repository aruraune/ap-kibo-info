# Unhurried I

[← factors](README.md)

JP 悠然・普通 · id `532077` · rarity 3 · type Special Effects

Mutates into: [Unhurried II](Unhurried_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Unhurried I

id `532077` · JP 悠然・普通 · internal 从容·普通

This Kibo gains 4 Energy every 20s.

> This Kibo gains 4 Energy every 20s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Support - Energy Focus I — Every 20s, gain 5 energy*
  - then applies element `532077002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532077001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Gain 5 Energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 400% |

  <details><summary>raw data</summary>

  element `532077002` (ConfigTSpElementParams) · maxCount -1, combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#4\|2#0`

  </details>

## Kibo that list it

- [Crimzol](../kibo/Crimzol.md) — innate factor pool
- [Dur](../kibo/Dur.md) — innate factor pool
- [Fifi](../kibo/Fifi.md) — innate factor pool
- [Firel](../kibo/Firel.md) — innate factor pool
- [Granzalos](../kibo/Granzalos.md) — innate factor pool
- [Gururu](../kibo/Gururu.md) — innate factor pool
- [Ignest](../kibo/Ignest.md) — innate factor pool
- [Inkchalk Haunt](../kibo/Inkchalk_Haunt.md) — innate factor pool
- [Inky & Chalky](../kibo/Inky__Chalky.md) — innate factor pool
- [Mimic](../kibo/Mimic.md) — innate factor pool
- [Raikaumo](../kibo/Raikaumo.md) — innate factor pool
- [Roccolo](../kibo/Roccolo.md) — innate factor pool
- [Rubeetle](../kibo/Rubeetle.md) — innate factor pool
- [Rubitz](../kibo/Rubitz.md) — innate factor pool
- [Seadro](../kibo/Seadro.md) — innate factor pool
- [Searock](../kibo/Searock.md) — innate factor pool
- [Senzaro](../kibo/Senzaro.md) — innate factor pool
