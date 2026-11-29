# Schnelf — Kibo Arena

JP シュネルフ · id `500001` · element Wind · tier 3 · race Unique, Beast · role Attack

[← Schnelf](../kibo/Schnelf.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wind bullet - damage — 20%-Wind attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `50400511` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Wind Blade — Skill

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Wind Blade - Damage — 160% - Wind Attribute - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `50100312` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Swiftwind Blade — Arena Special Skill

id `50000114` · JP 瞬風の刃 · internal 迅风刃 · element Wind

Fires 3 Spiral Wind Blades that repeatedly attack the same enemy, dealing Wind DMG.

> Swings its tail to fire 3 Spiral Wind Blades that repeatedly hit the same enemy. Each 1 blade deals Wind DMG equal to 53% of ATK every 0.5s for 3s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Invincible during pet ultimate*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `600041` (ConfigTBuffElementParams) · combineType Cover, frequency 1, elementType BuffElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to damage*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |

  <details><summary>raw data</summary>

  element `600042` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Pet ultimate universal invincibility, immune to control and knock-up*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |

  <details><summary>raw data</summary>

  element `600043` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Schnelf - Exclusive 2 - Wolf Wind Blade — Damage base*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 53% of current ATK of self |

  <details><summary>raw data</summary>

  element `500001038` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5300\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020001` · JP 特性 · internal 狼群

After an allied Kibo uses a Kibo Special Skill, this Kibo's next Kibo Special Skill fires 1 additional Spiral Wind Blade, dealing Wind DMG to enemies.

> When an allied Kibo uses a Kibo Special Skill, this Kibo fires 1 additional Spiral Wind Blade the next time it uses a Kibo Special Skill. Stacks up to 3 times. The count resets when this Kibo uses its Special Skill. Each blade deals Wind DMG equal to 30% of ATK every 0.5s for 3s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Swift Wolf - Wolf Pack - immune to own ultimate triggering wind blades*

  | Lv | duration |
  |---|---|
  | 1 | 5 s |

  <details><summary>raw data</summary>

  element `510200018` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Swift Wolf - Wolf Pack - trigger after ally casts skill*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510200012`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200011` (ConfigTTriggerElementParams) · combineType Coexist, elementType TriggerElement

  </details>

- **Buff** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Swift Wolf - Wolf Pack - next ultimate fires extra wind blades*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200012` (ConfigTBuffElementParams) · combineType Overlying, combineNumber 3, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Swift Wolf - Wolf Pack - clear Wolf Pack buff trigger*
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - then applies element `510200019`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200015` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Swift Wolf - Wolf Pack - clear Wolf Pack buff*

  | Lv | duration |
  |---|---|
  | 1 | 0.01 s |

  <details><summary>raw data</summary>

  element `510200019` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Swift Wolf - Wolf Pack - extra wind blade trigger *1*
  - condition 7 with param 510200012
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - chance roll: formula 101000 `IF(target.ELEMENT_LAYERS[M]=I,T,F)` → `IF(target.ELEMENT_LAYERS[510200012]=1,1,0)`
  - then applies element `510200012`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200013` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Swift Wolf - Wolf Pack - extra wind blade trigger *2*
  - condition 7 with param 510200012
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - chance roll: formula 101000 `IF(target.ELEMENT_LAYERS[M]=I,T,F)` → `IF(target.ELEMENT_LAYERS[510200012]=2,1,0)`
  - then applies element `510200012`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200016` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Swift Wolf - Wolf Pack - extra wind blade trigger *3*
  - condition 7 with param 510200012
  - condition 11 with param 14 (14 = the `skillTag` of Special Skills in skillsub_logic)
  - chance roll: formula 101000 `IF(target.ELEMENT_LAYERS[M]=I,T,F)` → `IF(target.ELEMENT_LAYERS[510200012]=3,1,0)`
  - then applies element `510200012`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200017` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Schnelf - Wolf Pack - Wind Blade Damage*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 30% of current ATK of self |

  <details><summary>raw data</summary>

  element `510200014` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

- **Change Lock Target** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bully the Weak — Change targeting - lowest HP*

  | Lv | duration |
  |---|---|
  | 1 | -0.001 s |

  <details><summary>raw data</summary>

  element `51020001` (ConfigTChangeLockTargetElementParams) · combineType Cover, elementType ChangeLockTargetElement

  duration: formula 5 `A` (ms)

  </details>

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): HP decreases by 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -30% |

  <details><summary>raw data</summary>

  element `5102101` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Bully the Weak - damage increase — 80%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 8000 |

  <details><summary>raw data</summary>

  element `51020000` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>
