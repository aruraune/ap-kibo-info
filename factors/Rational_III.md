# Rational III

[← factors](README.md)

JP 理性・卓越 · id `532091` · rarity 5 · type Survivability

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Rational III

id `532091` · JP 理性・卓越 · internal 理性·卓越

When this Kibo's HP drops below 50%, restores 6.6% of each ally's Max HP to that ally. Once per battle (1 time).

> When this Kibo's HP drops below 50%, restores 6.6% of each ally's Max HP to that ally. Once per battle (1 time).

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal-Shared Healing III-Enter Battle Trigger — When own HP is below 50%, all allies recover 6.6% max HP; (once per battle)*
  - then applies element `532091001`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532091003` (ConfigTTriggerElementParams) · maxCount 1, combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal-Shared Healing III — When own HP is below 50%, all allies recover 6.6% max HP; (once per battle)*
  - chance roll: formula 226 `IF(self.CURRENT_HEALTH/self.MAXHP[0]<Y/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]<5000/10000,1,0)`
  - then applies element `532091002`
  - then applies element `532091002`
  - then applies element `532091002`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532091001` (ConfigTTriggerElementParams) · maxCount 1, combineType Cover, exitBattleClear True, elementType TriggerElement

  </details>

- **Damage**
  *Developer note (machine-translated): All team restores 6.6% max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 6.6% of current Max HP of target |

  <details><summary>raw data</summary>

  element `532091002` (ConfigTDamageElementParams) · maxCount 1, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#660\|2#0`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal-Shared Healing III-Kibo Arena Entry Dedicated Trigger — When own HP is below 50%, all allies recover 6.6% max HP; (once per battle)*
  - then applies element `532091001`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `532091004` (ConfigTTriggerElementParams) · maxCount 1, combineType Cover, elementType TriggerElement

  </details>

## Kibo that list it

- [Clodime](../kibo/Clodime.md) — innate factor pool
- [Mokyun](../kibo/Mokyun.md) — innate factor pool
