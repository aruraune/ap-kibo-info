# Steady II

[← factors](README.md)

JP 堅実・優良 · id `532063` · rarity 4 · type Damage Boost

Mutates into: [Steady III](Steady_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Steady II

id `532063` · JP 堅実・優良 · internal 稳健·优良

Every 10s, increases this Kibo's ATK and DEF by 7.5% each for 5s.

> Every 10s, increases this Kibo's ATK and DEF by 7.5% each for 5s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Break - Charge II — [Class Factor] Every 3 times damage is dealt, the next damage's break efficiency increases by 20%*
  - then applies element `532063002`: **ATK +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Increase Attack by 7.5%, lasts 5s*
  - then applies element `532063003`: **DEF +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Increase Defense by 7.5%, lasts 5s*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532063001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Increase Attack by 7.5%, lasts 5s*

  duration: 5 s · amount: 7.5%

  <details><summary>raw data</summary>

  element `532063002` (ConfigTChangePropertyElementParams) · maxCount -1, time 5000, combineType Cover, combineNumber -1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#750\|2#0`

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Increase Defense by 7.5%, lasts 5s*

  duration: 5 s · amount: 7.5%

  <details><summary>raw data</summary>

  element `532063003` (ConfigTChangePropertyElementParams) · maxCount -1, time 5000, combineType Cover, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#750\|7#10000`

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
