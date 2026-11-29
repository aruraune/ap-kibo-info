# Focused II

[← factors](README.md)

JP 集中・優良 · id `532054` · rarity 4 · type Damage Boost

Mutates into: [Focused III](Focused_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Focused II

id `532054` · JP 集中・優良 · internal 专注·优良

After gaining a Mark, increases this Kibo's EX DMG by 23.4% for 15s. Does not stack.

> After gaining a Mark, increases this Kibo's EX DMG by 23.4% for 15s. Does not stack.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK - Harmonic Burst II — After gaining a mark, Overlimit DMG Bonus increases by 45% for 15s, cannot stack*
  - condition 8 with param 41
  - then applies element `532054002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532054001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): 532054 - Overlimit intensity increased*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 23.4% |

  <details><summary>raw data</summary>

  element `532054002` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2340\|2#0`

  </details>

## Kibo that list it

- [Fearclaw](../kibo/Fearclaw.md) — innate factor pool
- [Harcha](../kibo/Harcha.md) — innate factor pool
- [Kirami](../kibo/Kirami.md) — innate factor pool
- [Nightmit](../kibo/Nightmit.md) — innate factor pool
- [Starmy](../kibo/Starmy.md) — innate factor pool
