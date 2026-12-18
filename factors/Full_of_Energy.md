# Full of Energy

[← factors](README.md)

JP 元気いっぱい · id `533803` · rarity 6 · type Survivability

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 0 of 19200 (0.00%), pool 1002: weight 0 of 19900 (0.00%)

## Full of Energy

id `533803` · JP 元気いっぱい · internal 元气满满

Every 8s, this Kibo and its partner each restore 4% of their own Max HP.

> Every 8s, restores 15.5% of Max HP to this Kibo and its partner, based on their respective Max HP.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Restore 1.2% HP for self and character every 8s*
  - then applies element `533803002`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Restore 1.2% HP for self and character every 8s*
  - then applies element `533803002`: **Damage** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Restore 1.2% HP for self and character every 8s*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `533803001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Restore 1.2% HP for self and character every 8s*

  duration: none · damage: 4% of current Max HP[0] of target

  <details><summary>raw data</summary>

  element `533803002` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#400\|2#0`

  </details>

## Kibo that list it

- [Clodime](../kibo/Clodime.md) — shiny factor pool
- [Fiar](../kibo/Fiar.md) — shiny factor pool
- [Graintarg](../kibo/Graintarg.md) — shiny factor pool
- [Grainy](../kibo/Grainy.md) — shiny factor pool
- [Grenard](../kibo/Grenard.md) — shiny factor pool
- [Homiro](../kibo/Homiro.md) — shiny factor pool
- [Krisha](../kibo/Krisha.md) — shiny factor pool
- [Melomey](../kibo/Melomey.md) — shiny factor pool
- [Picarin](../kibo/Picarin.md) — shiny factor pool
- [Popoty](../kibo/Popoty.md) — shiny factor pool
- [Rainel](../kibo/Rainel.md) — shiny factor pool
- [Rainy](../kibo/Rainy.md) — shiny factor pool
- [Speekle](../kibo/Speekle.md) — shiny factor pool
- [Tidalest](../kibo/Tidalest.md) — shiny factor pool
- [Tsumo](../kibo/Tsumo.md) — shiny factor pool
- [Tsurnefi](../kibo/Tsurnefi.md) — shiny factor pool
- [Tweech](../kibo/Tweech.md) — shiny factor pool
- [Whoappo](../kibo/Whoappo.md) — shiny factor pool
- [Wood Petals](../kibo/Wood_Petals.md) — shiny factor pool
