# Fierce I

[← factors](README.md)

JP 猛烈・普通 · id `532050` · rarity 3 · type Damage Boost

Mutates into: [Fierce II](Fierce_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Fierce I

id `532050` · JP 猛烈・普通 · internal 凌厉·普通

When this Kibo uses its Kibo Special Skill, increases its ATK by 10% for 8s.

> When this Kibo uses its Kibo Special Skill, increases its ATK by 10% for 8s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK - Chain Rend I — [Class Output - Factor] When casting a skill, ATK increases by 15% for 8s*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `532050002`: **ATK +%** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): ATK increased by 15% for 8s*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532050001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): ATK increased by 15% for 8s*

  duration: 8 s · amount: 10%

  <details><summary>raw data</summary>

  element `532050002` (ConfigTChangePropertyElementParams) · maxCount -1, time 8000, combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0`

  </details>

## Kibo that list it

- [Airay](../kibo/Airay.md) — innate factor pool
- [Autamit](../kibo/Autamit.md) — innate factor pool
- [Breios](../kibo/Breios.md) — innate factor pool
- [Chiko](../kibo/Chiko.md) — innate factor pool
- [Flamme](../kibo/Flamme.md) — innate factor pool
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
- [Monya](../kibo/Monya.md) — innate factor pool
- [Pepperbird](../kibo/Pepperbird.md) — innate factor pool
- [Pepperling](../kibo/Pepperling.md) — innate factor pool
- [Puffershark](../kibo/Puffershark.md) — innate factor pool
- [Rageshark](../kibo/Rageshark.md) — innate factor pool
- [Raikaumo](../kibo/Raikaumo.md) — innate factor pool
- [Raithump](../kibo/Raithump.md) — innate factor pool
- [Scareclaw](../kibo/Scareclaw.md) — innate factor pool
- [Schnelf](../kibo/Schnelf.md) — innate factor pool
- [Shwoof](../kibo/Shwoof.md) — innate factor pool
- [Staray](../kibo/Staray.md) — innate factor pool
- [Sweega](../kibo/Sweega.md) — innate factor pool
- [Teaga](../kibo/Teaga.md) — innate factor pool
- [Thundel](../kibo/Thundel.md) — innate factor pool
- [Thundy](../kibo/Thundy.md) — innate factor pool
- [Voltest](../kibo/Voltest.md) — innate factor pool
