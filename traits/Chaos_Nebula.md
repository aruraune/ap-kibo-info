# Chaos Nebula

[← traits](README.md)

## Chaos Nebula

id `5101604` · JP カオスネビュラ · internal 混沌星云

After using a Kibo Special Skill, has a 20% chance to inflict a random effect from "Poison", "Laceration", "Freeze", and "Paralysis".

> After using a Kibo Special Skill, has a 20% chance to inflict a random effect from "Poison", "Laceration", "Freeze", and "Paralysis".

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Chaos Nebula — After casting a special skill, there is a 20% chance to randomly apply 1 of the following effects: Poison, Burn, Bleed, Freeze, Paralysis.*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>8000,1,0)`
  - then applies element `510160402`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510160401` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  Lv1: valueParam `1#0\|2#0`

  </details>

- **Conditional Selection** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Select Element*

  | Lv | duration |
  |---|---|
  | 1 | -1.0 (as stored) |

  <details><summary>raw data</summary>

  element `510160402` (ConfigTConditionalSelectionElementParams) · maxCount -1, combineType Cover, elementType ConditionalSelectionElement

  </details>

## Kibo with this trait

- [Nebulion](../kibo/Nebulion.md) — fixed trait
