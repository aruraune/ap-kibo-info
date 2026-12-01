# Altruistic III

[← factors](README.md)

JP 博愛・卓越 · id `532103` · rarity 5 · type Survivability

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Altruistic III

id `532103` · JP 博愛・卓越 · internal 博爱·卓越

When this Kibo uses its Kibo Special Skill, restores 2% of all allies' respective Max HP.

> When this Kibo uses its Kibo Special Skill, restores 2% of all allies' respective Max HP.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal - Final Healing III — When using ultimate, restore 3% max HP to the whole team*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `532103002`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Restore 3% Max HP to all allies*
  - then applies element `532103002`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Restore 3% Max HP to all allies*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532103001` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Restore 3% Max HP to all allies*

  duration: none · damage: 2% of current Max HP[0] of target

  <details><summary>raw data</summary>

  element `532103002` (ConfigTDamageElementParams) · maxCount -1, combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#200\|2#0`

  </details>

## Kibo that list it

- [Fiar](../kibo/Fiar.md) — innate factor pool
- [Picarin](../kibo/Picarin.md) — innate factor pool
- [Popoty](../kibo/Popoty.md) — innate factor pool
- [Speekle](../kibo/Speekle.md) — innate factor pool
- [Trango](../kibo/Trango.md) — innate factor pool
- [Whoappo](../kibo/Whoappo.md) — innate factor pool
