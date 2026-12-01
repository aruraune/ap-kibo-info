# Rational I

[← factors](README.md)

JP 理性・普通 · id `532089` · rarity 3 · type Survivability

Mutates into: [Rational II](Rational_II.md)

In general factor pools (`pet_dnapool`): pool 1000: weight 100 of 20000 (0.50%), pool 1001: weight 100 of 19200 (0.52%), pool 1002: weight 100 of 19900 (0.50%)

## Rational I

id `532089` · JP 理性・普通 · internal 理性·普通

When this Kibo's HP falls below 50%, heals all allies for 3.3% of their respective Max HP (up to 1 time per battle).

> When this Kibo's HP falls below 50%, heals all allies for 3.3% of their respective Max HP (up to 1 time per battle).

**Effects** ([how to read](../README.md#how-to-read-the-effects))

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal - Shared Healing I - Enter Battle Trigger — When own HP is below 50%, all allies recover 10% max HP; (once per battle)*
  - then applies element `532089001`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Heal - Shared Healing I — When own HP is below 50%, all allies recover 10% max HP; (once per battle)*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532089003` (ConfigTTriggerElementParams) · maxCount 1, combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal - Shared Healing I — When own HP is below 50%, all allies recover 10% max HP; (once per battle)*
  - chance roll: formula 226 `IF(self.CURRENT_HEALTH/self.MAXHP[0]<Y/10000,1,0)` → `IF(self.CURRENT_HEALTH/self.MAXHP[0]<5000/10000,1,0)`
  - then applies element `532089002`: **Damage** — *Developer note (machine-translated): All team restores 3.3% max HP*
  - then applies element `532089002`: **Damage** — *Developer note (machine-translated): All team restores 3.3% max HP*
  - then applies element `532089002`: **Damage** — *Developer note (machine-translated): All team restores 3.3% max HP*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532089001` (ConfigTTriggerElementParams) · maxCount 1, combineType Cover, exitBattleClear True, elementType TriggerElement

  </details>

- **Damage**
  *Developer note (machine-translated): All team restores 3.3% max HP*

  duration: none · damage: 3.3% of current Max HP[0] of target

  <details><summary>raw data</summary>

  element `532089002` (ConfigTDamageElementParams) · maxCount 1, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#330\|2#0`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Heal - Shared Healing I - [Arena] Enter Battle Trigger — When own HP is below 50%, all allies recover 10% max HP; (once per battle)*
  - then applies element `532089001`: **Trigger** · re-apply: overwrite (覆盖) — *Developer note (machine-translated): Heal - Shared Healing I — When own HP is below 50%, all allies recover 10% max HP; (once per battle)*

  duration: -1 (as stored)

  <details><summary>raw data</summary>

  element `532089004` (ConfigTTriggerElementParams) · maxCount 1, combineType Cover, elementType TriggerElement

  </details>

## Kibo that list it

- [Clodime](../kibo/Clodime.md) — innate factor pool
- [Mokoon](../kibo/Mokoon.md) — innate factor pool
