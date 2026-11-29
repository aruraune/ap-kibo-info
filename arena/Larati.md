# Larati — Kibo Arena

JP ララティ · id `500819` · element Lightning · tier 3 · race Fantasy, Spirit · role Support

[← Larati](../kibo/Larati.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Lightning Shot — Skill

id `5070012` · JP 雷弾 · internal 雷弹 · element Lightning

Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Lightning Orb - damage — 20%-Lightning element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `507002101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena Temporary] Flame Bomb (Lightning element) - damage — 160%-Lightning element-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `507001101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Larati's Seed — Arena Special Skill

id `50081905` · JP ララティの種 · internal 静电种子 · element Lightning

Deals continuous Lightning DMG to enemies and inflicts "Shock". "Shock": Taking a Lightning critical hit triggers 1 lightning bolt that deals Lightning DMG to the target.

> Fires a crackling seed that sticks to the enemy. It deals Lightning DMG equal to 94% of ATK 1 time every 5s, up to 4 times. Also inflicts "Shock" for 6s. "Shock": When the target takes Lightning CRIT DMG, calls down 1 lightning bolt that deals Lightning DMG equal to 3% of its Max HP to the target.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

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

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Exclusive - trigger element*
  - then applies element `500819006`

  | Lv | duration |
  |---|---|
  | 1 | 15.5 s |

  <details><summary>raw data</summary>

  element `500819004` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Exclusive - Intermittent Lightning Strike damage — 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 94% of current ATK of self |

  <details><summary>raw data</summary>

  element `500819006` (ConfigTDamageElementParams) · combineType Cover, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#9400\|2#0\|7#10000`

  </details>

- **Buff** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Electric-attribute generic - electrified state*

  | Lv | duration |
  |---|---|
  | 1 | 6 s |

  <details><summary>raw data</summary>

  element `500175024` (ConfigTBuffElementParams) · combineType Cover, elementType BuffElement

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Electric-attribute generic - triggered when taking an Electric-attribute crit while electrified — Trigger lightning*
  - condition 8 with param 37
  - then applies element `500175026`

  | Lv | duration |
  |---|---|
  | 1 | 6 s |

  <details><summary>raw data</summary>

  element `500175025` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Electric-attribute generic - electrified triggers lightning damage — 3% max HP*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 3% of current Max HP of target |

  <details><summary>raw data</summary>

  element `500175026` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  </details>

## Trait — Arena Trait

id `5102820` · JP 特性 · internal 静电

While on-field, increases Lightning DMG Taken by all enemies on the field.

> While on-field, increases the Lightning DMG taken by all enemies on the field by 20%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Nebula Io - aura increasing enemy damage taken*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510282003` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Reduce enemy Lightning Resistance*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -2000 |

  <details><summary>raw data</summary>

  element `510282002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>
