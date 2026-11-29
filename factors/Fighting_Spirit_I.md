# Fighting Spirit I

[← factors](README.md)

JP 闘志・普通 · id `532041` · rarity 3 · type Damage Boost

Mutates into: [Fighting Spirit II](Fighting_Spirit_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Fighting Spirit I

id `532041` · JP 闘志・普通 · internal 奋发·普通

After this Kibo deals DMG, increases its ATK by 0.4% for 16s, up to 8%.

> After this Kibo deals DMG, increases its ATK by 0.4% for 16s, up to 8%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK - Break Toughness I — After dealing damage, ATK increases by 1% for 16s, up to a maximum of 20%*
  - then applies element `532041002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532041001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: stack (叠加)
  *Developer note (machine-translated): ATK increased by 1% for 16s, up to a maximum of 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 0.4% |

  <details><summary>raw data</summary>

  element `532041002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 20, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#40\|2#0`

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
