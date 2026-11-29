# Focused I

[← factors](README.md)

JP 集中・普通 · id `532053` · rarity 3 · type Damage Boost

Mutates into: [Focused II](Focused_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Focused I

id `532053` · JP 集中・普通 · internal 专注·普通

After gaining a Mark, increases this Kibo's EX DMG by 15.6% for 15s. Does not stack.

> After gaining a Mark, increases this Kibo's EX DMG by 15.6% for 15s. Does not stack.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK - Harmonic Burst I — After gaining a mark, Overlimit DMG Bonus increases by 30% for 15s, cannot stack*
  - condition 8 with param 41
  - then applies element `532053002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532053001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **MASTERY +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Overlimit damage bonus increased by 30% for 15s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 15.6% |

  <details><summary>raw data</summary>

  element `532053002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1560\|2#0`

  </details>

## Kibo that list it

- [Fearclaw](../kibo/Fearclaw.md) — innate factor pool
- [Harcha](../kibo/Harcha.md) — innate factor pool
- [Kirami](../kibo/Kirami.md) — innate factor pool
- [Nightmit](../kibo/Nightmit.md) — innate factor pool
- [Starmy](../kibo/Starmy.md) — innate factor pool
