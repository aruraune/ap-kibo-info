# Fighting Spirit II

[← factors](README.md)

JP 闘志・優良 · id `532042` · rarity 4 · type Damage Boost

Mutates into: [Fighting Spirit III](Fighting_Spirit_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Fighting Spirit II

id `532042` · JP 闘志・優良 · internal 奋发·优良

After this Kibo deals DMG, increases its ATK by 0.6%, up to 12%, for 16s.

> After this Kibo deals DMG, increases its ATK by 0.6%, up to 12%, for 16s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK - Break Toughness II — After dealing damage, ATK increases by 1.5% for 16s, up to a maximum of 30%*
  - then applies element `532042002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532042001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): ATK increased by 1.5% for 16s, up to a maximum of 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 0.6% |

  <details><summary>raw data</summary>

  element `532042002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 20, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#60\|2#0`

  </details>

## Kibo that list it

- [Autamit](../kibo/Autamit.md) — innate factor pool
- [Bomark](../kibo/Bomark.md) — innate factor pool
- [Fearclaw](../kibo/Fearclaw.md) — innate factor pool
- [Kirami](../kibo/Kirami.md) — innate factor pool
- [Maelshark](../kibo/Maelshark.md) — innate factor pool
- [Nightmit](../kibo/Nightmit.md) — innate factor pool
- [Rageshark](../kibo/Rageshark.md) — innate factor pool
- [Scareclaw](../kibo/Scareclaw.md) — innate factor pool
- [Starmy](../kibo/Starmy.md) — innate factor pool
