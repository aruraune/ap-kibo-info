# Indomitable I

[← factors](README.md)

JP 不屈・普通 · id `532095` · rarity 3 · type Survivability

Mutates into: [Indomitable II](Indomitable_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Indomitable I

id `532095` · JP 不屈・普通 · internal 不屈不挠·普通

While this Kibo is below 50% HP, increases its Healing Bonus by 20%.

> While this Kibo is below 50% HP, increases its Healing Bonus by 20%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal - Critical Healing I — When own HP is below 50%, healing effect increases by 10%*
  - chance roll: formula 211 `IF(self.CURRENT_HEALTH/self.MAXHP[0]<Z/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]<5000/10000,1,0)`
  - then applies element `532095002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532095001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **SHOOT_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): When own HP is below 50%, healing effect increases by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1.2 s | 2000 |

  <details><summary>raw data</summary>

  element `532095002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SHOOT_HEALUP, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0`

  </details>

## Kibo that list it

- [Camereus](../kibo/Camereus.md) — innate factor pool
- [Graintarg](../kibo/Graintarg.md) — innate factor pool
- [Grainy](../kibo/Grainy.md) — innate factor pool
- [Grenard](../kibo/Grenard.md) — innate factor pool
- [Homiro](../kibo/Homiro.md) — innate factor pool
- [Rainel](../kibo/Rainel.md) — innate factor pool
- [Rainy](../kibo/Rainy.md) — innate factor pool
- [Tidalest](../kibo/Tidalest.md) — innate factor pool
- [Tsulief](../kibo/Tsulief.md) — innate factor pool
- [Tsumo](../kibo/Tsumo.md) — innate factor pool
- [Tsurnefi](../kibo/Tsurnefi.md) — innate factor pool
- [Tweech](../kibo/Tweech.md) — innate factor pool
- [Vindest](../kibo/Vindest.md) — innate factor pool
- [Woodel](../kibo/Woodel.md) — innate factor pool
- [Woody](../kibo/Woody.md) — innate factor pool
