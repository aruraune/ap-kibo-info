# Birdling — Kibo Arena

JP キャベッコ · id `500297` · element Wood Attribute · tier 3 · race Unique, Feather · role Attack

[← Birdling](../kibo/Birdling_500297.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Flying Leaf - damage — 20% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `505001201` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Energy Orb - damage — 160%-Wood element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `50500312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Energy Orb Rework - damage — 12.5% - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 12.5% of current ATK of self |

  <details><summary>raw data</summary>

  element `50513101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

## Seed Bomb — Arena Special Skill

id `50002310` · JP 種爆弾 · internal 种子爆弹 · element Wood Attribute

Fires seeds, dealing Wood DMG to enemies.

> Fires seeds at enemies, dealing Wood DMG equal to 445% of ATK.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Damage element — Single trigger, deal [type] damage 128 to the target*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 445% of current ATK of self |

  <details><summary>raw data</summary>

  element `500023009` (ConfigTDamageElementParams) · combineType Cover, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#44500\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (weak floating cannon)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600017` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Drifting Leaf Scatter - Damage — - Wood attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `50500211` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (weak)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600014` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Scatter Bomb collision damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0 |

  <details><summary>raw data</summary>

  element `50502301` (ConfigTDamageElementParams) · combineType Cover, combineNumber 1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

## Trait — Arena Trait

id `51020024` · JP 特性 · internal 叶绿素

While on-field, periodically restores Deployment Cost.

> While on-field, restores 1 Deployment Cost every 15s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Rookie - while on the field, restore action points every 15s*
  - then applies element `510200245`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200241` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Change Ki Bo Versus Cost** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Rookie - restore action points — Immediately gain 1 COST*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `510200245` (ConfigTChangeKiBoVersusCostParams) · combineType Cover, combineNumber -1, elementType ChangeKiBoVersusCostElement

  Lv1: valueParam `1#1\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: mutually exclusive (互斥)
  *Developer note (machine-translated): Deploy Support II - passive trigger — Triggers once every 8s*

  | Lv | duration |
  |---|---|
  | 1 | 114.514 s |

  <details><summary>raw data</summary>

  element `51020010` (ConfigTTriggerElementParams) · combineType MutuallyExclusive, combineNumber -1, elementType TriggerElement

  </details>

- **ATK +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): Attack decreased by 60%.*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -60% |

  <details><summary>raw data</summary>

  element `5102105` (ConfigTChangePropertyElementParams) · combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **Change Ki Bo Versus Cost** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Rookie - when an allied Kibo on the field dies, restore COST — Immediately gain 1 COST*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `510200243` (ConfigTChangeKiBoVersusCostParams) · combineType Cover, combineNumber -1, elementType ChangeKiBoVersusCostElement

  Lv1: valueParam `1#1\|2#0\|7#10000`

  </details>

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Rookie - HP increased by 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 20% |

  <details><summary>raw data</summary>

  element `510200244` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
