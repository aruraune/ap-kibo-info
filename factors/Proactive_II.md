# Proactive II

[← factors](README.md)

JP 行動派・優良 · id `532060` · rarity 4 · type Damage Boost

Mutates into: [Proactive III](Proactive_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Proactive II

id `532060` · JP 行動派・優良 · internal 行动派·优良

Every 10 times this Kibo deals DMG, increases its ATK by 13.1% for 8s. Does not stack.

> Every 10 times this Kibo deals DMG, increases its ATK by 13.1% for 8s. Does not stack.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): After triggering Break, ATK increases by 30%, lasts until the end of battle, does not stack*
  - then applies element `532060002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532060001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Attack +30%, lasts until the end of battle*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | 13.1% |

  <details><summary>raw data</summary>

  element `532060002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1310\|2#0`

  </details>

## Kibo that list it

- [Boaraga](../kibo/Boaraga.md) — innate factor pool
- [Bromol](../kibo/Bromol.md) — innate factor pool
- [Bron](../kibo/Bron.md) — innate factor pool
- [Heavylo](../kibo/Heavylo.md) — innate factor pool
- [King Raga](../kibo/King_Raga.md) — innate factor pool
- [Nyahoo](../kibo/Nyahoo.md) — innate factor pool
- [Owlnighter](../kibo/Owlnighter.md) — innate factor pool
- [Ponylo](../kibo/Ponylo.md) — innate factor pool
