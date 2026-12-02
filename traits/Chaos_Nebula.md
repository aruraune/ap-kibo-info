# Chaos Nebula

[← traits](README.md)

## Chaos Nebula

<img src="../img/skill/tex_icon_petskill_508001_0.png" width="48" alt="">

id `5101604` · JP カオスネビュラ · internal 混沌星云

After using a Kibo Special Skill, has a 20% chance to inflict a random effect from "Poison", "Laceration", "Freeze", and "Paralysis".

> After using a Kibo Special Skill, has a 20% chance to inflict a random effect from "Poison", "Laceration", "Freeze", and "Paralysis".

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Chaos Nebula — After casting a special skill, there is a 20% chance to randomly apply 1 of the following effects: Poison, Burn, Bleed, Freeze, Paralysis.*
  - chance roll: formula 200001 `IF(RANDOM>Z,1,0)` → `IF(RANDOM>8000,1,0)` = **19.99%** chance
  - then applies element `510160402`: **Conditional Selection** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Select Element*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `510160401` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  Lv1: valueParam `1#0\|2#0`

  </details>

- **Conditional Selection** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Select Element*

  duration: -1.0 (as stored)

  <details><summary>raw data</summary>

  element `510160402` (ConfigTConditionalSelectionElementParams) · maxCount -1, combineType Cover, elementType ConditionalSelectionElement

  </details>

## Kibo with this trait

- [Nebula Eon](../kibo/Nebula_Eon.md) — fixed trait
