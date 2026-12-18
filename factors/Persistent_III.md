# Persistent III

[← factors](README.md)

JP 粘り強い・卓越 · id `532094` · rarity 5 · type Survivability

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Persistent III

id `532094` · JP 粘り強い・卓越 · internal 坚韧·卓越

Increases all allies' Healing Received by 3.2%.

> Increases all allies' Healing Received by 3.2%.

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **SUFFER_HEALUP flat +** · re-apply: coexist (共存)
  *Developer note (machine-translated): All allies' healing received increased by 3.2% — Purple*

  duration: -1 (as stored) · amount: 320

  <details><summary>raw data</summary>

  element `532094006` (ConfigTChangePropertyElementParams) · time -1, combineType Coexist, combineNumber 5, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal-Revive III — When HP is below 30%, on-field units gain 1 buff of continuous healing, lasts 5s, restore 3% max HP per second*
  - chance roll: formula 226 `IF(self.CURRENT_HEALTH/self.MAXHP[0]<Y/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]<3000/10000,1,0)`
  - then applies element `532094002`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Pet Trigger*
  - then applies element `532094004`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Character Trigger*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532094001` (ConfigTTriggerElementParams) · maxCount 1, combineType Cover, exitBattleClear True, elementType TriggerElement

  Lv1: valueParam `1#320\|2#0`

  </details>

## Kibo that list it

- [Folimelus](../kibo/Folimelus.md) — innate factor pool
- [Graintarg](../kibo/Graintarg.md) — innate factor pool
- [Grainy](../kibo/Grainy.md) — innate factor pool
- [Grenard](../kibo/Grenard.md) — innate factor pool
- [Homiro](../kibo/Homiro.md) — innate factor pool
- [Rainel](../kibo/Rainel.md) — innate factor pool
- [Rainy](../kibo/Rainy.md) — innate factor pool
- [Tidalest](../kibo/Tidalest.md) — innate factor pool
- [Tsumo](../kibo/Tsumo.md) — innate factor pool
- [Tsurnefi](../kibo/Tsurnefi.md) — innate factor pool
- [Tweech](../kibo/Tweech.md) — innate factor pool
- [Vindest](../kibo/Vindest.md) — innate factor pool
- [Wood Petals](../kibo/Wood_Petals.md) — innate factor pool
- [Woodel](../kibo/Woodel.md) — innate factor pool
- [Woody](../kibo/Woody.md) — innate factor pool
