# Unrivaled Strength

[← factors](README.md)

JP 剛力無双 · id `536027` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Unrivaled Strength

id `536027` · JP 剛力無双 · internal 无坚不摧

Each time this Kibo deals DMG, increases its Break Efficiency by an additional 3% for 10s. Max 5 stacks.

> Each time this Kibo deals DMG, increases its Break Efficiency by an additional 3% for 10s. Max 5 stacks.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Ice Shatter — Each time damage is dealt, stack 10% break; stacks up to 5 times;*
  - then applies element `536027002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `536027001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **WDM_TAG_HEAVYATTACK flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Each time damage is dealt, stack 3% break; max 5 stacks;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 300 |

  <details><summary>raw data</summary>

  element `536027002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 5, attributeID WDM_TAG_HEAVYATTACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#300\|2#0`

  </details>

## Kibo that list it

- [Sharbit](../kibo/Sharbit.md) — innate factor pool
- [Snowbow](../kibo/Snowbow.md) — innate factor pool
- [Snowmy](../kibo/Snowmy.md) — innate factor pool
