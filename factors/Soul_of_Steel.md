# Soul of Steel

[← factors](README.md)

JP 鋼の魂 · id `536028` · rarity 5 · type Damage Boost

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Soul of Steel

id `536028` · JP 鋼の魂 · internal 顽强斗志

While this Kibo is below 50% HP, increases its ATK by 28.5%.

> While this Kibo is below 50% HP, increases its ATK by 28.5%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Fighter's Will — When HP is below 50%, ATK increases by 30%*
  - chance roll: formula 226 `IF(self.CURRENT_HEALTH/self.MAXHP[0]<Y/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]<5000/10000,1,0)`
  - then applies element `536028002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `536028001` (ConfigTTriggerElementParams) · maxCount -1, combineType Cover, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): When HP is below 50%, Attack increases by 28.5%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1.2 s | 28.5% |

  <details><summary>raw data</summary>

  element `536028002` (ConfigTChangePropertyElementParams) · maxCount 1, combineType Cover, attributeID ATK, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2850\|2#0`

  </details>

## Kibo that list it

- [Airo](../kibo/Airo.md) — innate factor pool
- [Giganshaula](../kibo/Giganshaula.md) — innate factor pool
- [Trimanda](../kibo/Trimanda.md) — innate factor pool
