# Raikaumo — Kibo Arena

JP ライカウモ · id `500082` · element Lightning, Earth · tier 5 · race Unique, Beast · role Attack

[← Raikaumo](../kibo/Raikaumo.md) · [arena index](README.md)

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

## Thunder Crown's Power — Arena Special Skill

id `50008206` · JP 雷冠の力 · internal 雷冠之力 · element Lightning

Slams the ground, dealing Lightning DMG to enemies and granting this Kibo a shield. Also summons several orbiting Lightning Orbs, dealing Lightning DMG to enemies hit.

> Slams the ground, dealing up to 256% of ATK as Lightning DMG and gaining a shield equal to 10% of Max HP for 10s. Also summons several orbiting Lightning Orbs for 5s that deal Lightning DMG equal to 60% of ATK on hit.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Raikaumo - Exclusive 1 - Thunderfall Power stomp damage — 60%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 256% of current ATK of self |

  <details><summary>raw data</summary>

  element `500082010` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#25600\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Raikaumo ultimate freeze — Freeze*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500082005` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber 1, elementType FreezeFrameElement

  </details>

- **Displacement** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Raikaumo - knockback*

  | Lv | duration |
  |---|---|
  | 1 | 0.25 s |

  <details><summary>raw data</summary>

  element `500082016` (ConfigTDisplacementElementParams) · combineType Cover, elementType DisplacementElement

  </details>

- **Shield** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Raikaumo] Exclusive - Self shield — 10% max HP*

  | Lv | duration | shield |
  |---|---|---|
  | 1 | 10 s | 10% of current Max HP of self |

  <details><summary>raw data</summary>

  element `500082014` (ConfigTShieldElementParams) · combineType Coexist, combineNumber -1, elementType ShieldElement

  shield: formula 104 `(self.MAXHP[0]*A)/10000`

  duration: formula 12 `B` (ms)

  Lv1: valueParam `1#1000\|2#10000\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill screen shake (very strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600019` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Raikaumo - Exclusive 1 - Thunderfall Power bullet damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 60% of current ATK of self |

  <details><summary>raw data</summary>

  element `500082011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  Lv1: valueParam `1#6000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Raikaumo - Exclusive 1 - Thunderfall Power bullet damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 35% of current ATK of self |

  <details><summary>raw data</summary>

  element `500082002` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **ATK +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Raikaumo - Exclusive 1 - Thunderfall Power attack buff — 16*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 8 s | 10% |

  <details><summary>raw data</summary>

  element `500082008` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **ELEC_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Thunder element damage bonus increased — 20%, 16s*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 2000 |

  <details><summary>raw data</summary>

  element `500082009` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020082` · JP 特性 · internal 雷冠

Increases this Kibo's Max HP. Increases this Kibo's CRIT Rate each time it takes DMG. Can stack.

> Increases own Max HP by 10%. Taking DMG increases own CRIT Rate by 2% for 10s. Max 10 stacks.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **MAXHP +%** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Raikaumo - HP increased — 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 10% |

  <details><summary>raw data</summary>

  element `510200821` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Raikaumo - on hit trigger — Each stack adds 2% crit*
  - then applies element `510200823`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510200822` (ConfigTTriggerElementParams) · combineType Cover, combineNumber -1, elementType TriggerElement

  </details>

- **CRI flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Thunder Crown - Crit rate increased 2%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | 200 |

  <details><summary>raw data</summary>

  element `510200823` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#200\|2#0\|7#10000`

  </details>

- **CRI_DMG flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): [Arena] Thunder Crown - Crit damage increased 1%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 400 |

  <details><summary>raw data</summary>

  element `510200824` (ConfigTChangePropertyElementParams) · combineType Overlying, combineNumber 12, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#400\|2#0\|7#10000`

  </details>
