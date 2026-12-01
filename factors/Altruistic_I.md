# Altruistic I

[← factors](README.md)

JP 博愛・普通 · id `532101` · rarity 3 · type Survivability

Mutates into: [Altruistic II](Altruistic_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Altruistic I

id `532101` · JP 博愛・普通 · internal 博爱·普通

When this Kibo uses its Kibo Special Skill, restores 1% of each ally's Max HP to that ally.

> When this Kibo uses its Kibo Special Skill, restores 1% of each ally's Max HP to that ally.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal - Final Healing I — When using ultimate, restore 1% max HP to the whole team*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `532101002`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Restore 1% Max HP to all allies*
  - then applies element `532101002`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Restore 1% Max HP to all allies*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532101001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Restore 1% Max HP to all allies*

  duration: none · damage: 1% of current Max HP[0] of target

  <details><summary>raw data</summary>

  element `532101002` (ConfigTDamageElementParams) · maxCount -1, combineType Cover, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#100\|2#0`

  </details>

## Kibo that list it

- [Fiar](../kibo/Fiar.md) — innate factor pool
- [Picarin](../kibo/Picarin.md) — innate factor pool
- [Popoty](../kibo/Popoty.md) — innate factor pool
- [Speekle](../kibo/Speekle.md) — innate factor pool
- [Trango](../kibo/Trango.md) — innate factor pool
- [Whoappo](../kibo/Whoappo.md) — innate factor pool
