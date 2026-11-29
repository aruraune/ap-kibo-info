# Mimic — Kibo Arena

JP ミミック · id `500602` · element Dark · tier 3 · race Fantasy, Elemental · role Support

[← Mimic](../kibo/Mimic.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Fireball (Dark) - damage — 20% - Dark - Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `509001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame bullet (Dark attribute) - damage — 160%-Dark attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `509002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Gloomy Mist — Arena Special Skill

id `50060204` · JP 仄暗い霧 · internal 幽幽雾气 · element Dark

Breathes mist ahead. Enemies inside take continuous Dark DMG and increased Dark DMG Taken, and are inflicted with "Slow". "Slow": Reduces the target's Movement Speed.

> Continuously breathes mist forward, dealing up to 164% of ATK as Dark DMG to enemies inside and increasing the Dark DMG they take by 20%. Also inflicts "Slow" for 10s. When the mist clears, deals Dark DMG equal to 357% of ATK to enemies still inside. "Slow": Reduces the bearer's Movement Speed by 20%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **SPEED_RATIO flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - slow*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -2000 |

  <details><summary>raw data</summary>

  element `500602020` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 1, attributeID SPEED_RATIO, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - Damage — 45.4%, five times total, 227 total*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 82% of current ATK of self |

  <details><summary>raw data</summary>

  element `500602021` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#8200\|2#0\|7#10000`

  </details>

- **DARK_DEFENSE +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic Mist - Dark Resist Down*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -20% |

  <details><summary>raw data</summary>

  element `500602034` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Mist - Burst Damage — 143%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 357% of current ATK of self |

  <details><summary>raw data</summary>

  element `500602023` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#35700\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Rainel combo skill*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `500602001` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - stack trigger — 5 - stun*
  - condition 2 with param 500602025
  - then applies element `500602023`
  - then applies element `500213016`

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |

  <details><summary>raw data</summary>

  element `500602022` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Control** · re-apply: coexist (共存)
  *Developer note (machine-translated): Gururu - stun - 5s*

  | Lv | duration |
  |---|---|
  | 1 | 5 s |

  <details><summary>raw data</summary>

  element `500213016` (ConfigTControlElementParams) · combineType Coexist, combineNumber -1, elementType ControlElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - stack trigger — 4-5 stacks*
  - condition 2 with param 500602026
  - then applies element `500602025`

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |

  <details><summary>raw data</summary>

  element `500602024` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 5-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.6 s |

  <details><summary>raw data</summary>

  element `500602025` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 4-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.6 s |

  <details><summary>raw data</summary>

  element `500602026` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 3-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.6 s |

  <details><summary>raw data</summary>

  element `500602027` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 2-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.6 s |

  <details><summary>raw data</summary>

  element `500602028` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Immune** · re-apply: coexist (共存)
  *Developer note (machine-translated): Mist - 1-stack mark*

  | Lv | duration |
  |---|---|
  | 1 | 0.6 s |

  <details><summary>raw data</summary>

  element `500602029` (ConfigTImmuneElementParams) · combineType Coexist, combineNumber -1, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - stack trigger — 3-4 stacks*
  - condition 2 with param 500602027
  - then applies element `500602026`

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |

  <details><summary>raw data</summary>

  element `500602030` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - stack trigger — 2-3 stacks*
  - condition 2 with param 500602028
  - then applies element `500602027`

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |

  <details><summary>raw data</summary>

  element `500602031` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - stack trigger — 1-2 stacks*
  - condition 2 with param 500602029
  - then applies element `500602028`

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |

  <details><summary>raw data</summary>

  element `500602032` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mist - stack trigger — 0-1 stacks*
  - condition 2 with param 500602020
  - then applies element `500602029`

  | Lv | duration |
  |---|---|
  | 1 | 0.3 s |

  <details><summary>raw data</summary>

  element `500602033` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

## Trait — Arena Trait

id `510200602` · JP 特性 · internal 宝藏

While on-field, increases the DEF of allied Kibo on the field. When near death, restores Energy to allied Kibo.

> While on-field, increases DEF of on-field allied Kibo by 15%. When near defeat, restores 100 Energy to allied Kibo.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic - death trigger — All allied Kibo recover 200 energy*
  - then applies element `510602014`
  - then applies element `510602014`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510602015` (ConfigTTriggerElementParams) · combineType Cover, combineNumber 1, elementType TriggerElement

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic - Energy on Death — Immediately gain 200 energy*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 10000% |

  <details><summary>raw data</summary>

  element `510602014` (ConfigTSpElementParams) · combineType Cover, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#100\|2#0\|7#10000`

  </details>

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic - defense boost to allies in range — 10% defense*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510468028` (ConfigTAreaElementParams) · combineType Cover, combineNumber 1, elementType Area

  </details>

- **DEF +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Mimic - Defense increase for allies within range — 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1 s | 15% |

  <details><summary>raw data</summary>

  element `510468029` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber -1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1500\|2#0\|7#10000`

  </details>
