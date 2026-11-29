# Fierce II

[← factors](README.md)

JP 猛烈・優良 · id `532051` · rarity 4 · type Damage Boost

Mutates into: [Fierce III](Fierce_III.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Fierce II

id `532051` · JP 猛烈・優良 · internal 凌厉·优良

When this Kibo uses its Kibo Special Skill, increases its ATK by 15% for 8s.

> When this Kibo uses its Kibo Special Skill, increases its ATK by 15% for 8s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK - Chain Rend II — When casting a skill, ATK increases by 20% for 8s*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `532051002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532051001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK increased by 20% for 8s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | 15% |

  <details><summary>raw data</summary>

  element `532051002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1500\|2#0`

  </details>

## Kibo that list it

- [Autamit](../kibo/Autamit.md) — innate factor pool
- [Bomark](../kibo/Bomark.md) — innate factor pool
- [Breios](../kibo/Breios.md) — innate factor pool
- [Chiko](../kibo/Chiko.md) — innate factor pool
- [Flamme](../kibo/Flamme.md) — innate factor pool
- [Flammy](../kibo/Flammy.md) — innate factor pool
- [Flyly](../kibo/Flyly.md) — innate factor pool
- [Frozest](../kibo/Frozest.md) — innate factor pool
- [Galtigar](../kibo/Galtigar.md) — innate factor pool
- [Icel](../kibo/Icel.md) — innate factor pool
- [Icy](../kibo/Icy.md) — innate factor pool
- [Igneep](../kibo/Igneep.md) — innate factor pool
- [Leoburn](../kibo/Leoburn.md) — innate factor pool
- [Maefon](../kibo/Maefon.md) — innate factor pool
- [Maelshark](../kibo/Maelshark.md) — innate factor pool
- [Maewolf](../kibo/Maewolf.md) — innate factor pool
- [Melareed](../kibo/Melareed.md) — innate factor pool
- [Mephi](../kibo/Mephi.md) — innate factor pool
- [Monya](../kibo/Monya.md) — innate factor pool
- [Pepperbird](../kibo/Pepperbird.md) — innate factor pool
- [Pepperling](../kibo/Pepperling.md) — innate factor pool
- [Pyonru](../kibo/Pyonru.md) — innate factor pool
- [Rageshark](../kibo/Rageshark.md) — innate factor pool
- [Raikaumo](../kibo/Raikaumo.md) — innate factor pool
- [Raithump](../kibo/Raithump.md) — innate factor pool
- [Scareclaw](../kibo/Scareclaw.md) — innate factor pool
- [Schnelf](../kibo/Schnelf.md) — innate factor pool
- [Staray](../kibo/Staray.md) — innate factor pool
- [Starmy of the Perishing Light](../kibo/Starmy_of_the_Perishing_Light.md) — innate factor pool
- [Sugarcheep](../kibo/Sugarcheep.md) — innate factor pool
- [Sweega](../kibo/Sweega.md) — innate factor pool
- [Teaga](../kibo/Teaga.md) — innate factor pool
- [Thundel](../kibo/Thundel.md) — innate factor pool
- [Thundy](../kibo/Thundy.md) — innate factor pool
- [Voltest](../kibo/Voltest.md) — innate factor pool
