# Lively I

[← factors](README.md)

JP 快活・普通 · id `532071` · rarity 3 · type Damage Boost

Mutates into: [Lively II](Lively_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Lively I

id `532071` · JP 快活・普通 · internal 开心果·普通

At the start of battle, increases all allies' CRIT Rate by 3% for 10s.

> At the start of battle, increases all allies' CRIT Rate by 3% for 10s.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Support - Crit boost I — After battle starts, whole team's Crit +3% for 10s*
  - then applies element `532071002`: **CRI flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Support - Crit boost I — [Class Factor] After battle starts, whole team crit increases by 3% for 10s*
  - then applies element `532071002`: **CRI flat +** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Support - Crit boost I — [Class Factor] After battle starts, whole team crit increases by 3% for 10s*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532071001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Support - Crit boost I — [Class Factor] After battle starts, whole team crit increases by 3% for 10s*

  duration: 10 s · amount: 300

  <details><summary>raw data</summary>

  element `532071002` (ConfigTChangePropertyElementParams) · maxCount -1, time 10000, combineType Cover, attributeID CRI, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#300\|2#0`

  </details>

## Kibo that list it

- [Browdy](../kibo/Browdy.md) — innate factor pool
- [Chiko](../kibo/Chiko.md) — innate factor pool
- [Cobaltag](../kibo/Cobaltag.md) — innate factor pool
- [Corovulpe](../kibo/Corovulpe.md) — innate factor pool
- [Fidro](../kibo/Fidro.md) — innate factor pool
- [Firock](../kibo/Firock.md) — innate factor pool
- [Floratail](../kibo/Floratail.md) — innate factor pool
- [Foundy](../kibo/Foundy.md) — innate factor pool
- [Fulief](../kibo/Fulief.md) — innate factor pool
- [Fumo](../kibo/Fumo.md) — innate factor pool
- [Furnefi](../kibo/Furnefi.md) — innate factor pool
- [Gadori](../kibo/Gadori.md) — innate factor pool
- [Galtigar](../kibo/Galtigar.md) — innate factor pool
- [Gayak](../kibo/Gayak.md) — innate factor pool
- [Goldleaf Oni](../kibo/Goldleaf_Oni.md) — innate factor pool
- [Kinoka](../kibo/Kinoka.md) — innate factor pool
- [Larappo](../kibo/Larappo.md) — innate factor pool
- [Larati](../kibo/Larati.md) — innate factor pool
- [Leafox](../kibo/Leafox.md) — innate factor pool
- [Maefon](../kibo/Maefon.md) — innate factor pool
- [Maewolf](../kibo/Maewolf.md) — innate factor pool
- [Melomey](../kibo/Melomey.md) — innate factor pool
- [Radiva](../kibo/Radiva.md) — innate factor pool
- [Rafau](../kibo/Rafau.md) — innate factor pool
- [Reemo](../kibo/Reemo.md) — innate factor pool
- [Rulief](../kibo/Rulief.md) — innate factor pool
- [Rulnefi](../kibo/Rulnefi.md) — innate factor pool
- [Sapitz](../kibo/Sapitz.md) — innate factor pool
- [Sapphiras](../kibo/Sapphiras.md) — innate factor pool
- [Shwoof](../kibo/Shwoof.md) — innate factor pool
- [Teaga](../kibo/Teaga.md) — innate factor pool
