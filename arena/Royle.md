# Royle — Kibo Arena

JP ロイレー · id `500309` · element Light · tier 5 · race Unique, Beast · role Attack

[← Royle](../kibo/Royle.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Light Missile - Damage — 20%-Light Attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 20% of current ATK of self |

  <details><summary>raw data</summary>

  element `501001103` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Big Light Orb-Damage — 160%-Light Attribute-Magic*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 160% of current ATK of self |

  <details><summary>raw data</summary>

  element `508005101` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 101 `(self.ATK[0]*A)/10000`

  </details>

## Radiant Combo — Arena Special Skill

id `50030906` · JP 光耀連撃 · internal 光耀连袭 · element Light

Rains beams down on enemies, dealing Light DMG and increasing their Light DMG Taken.

> Fires multiple piercing beams at the target area in succession, dealing up to 486% of ATK as Light DMG. Increases enemy Light DMG Taken by 20% for 16s.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **LIGHT_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Royle Exclusive 1 - Light Feather Fall light pillar light resistance reduction — Reduce light resistance*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -2000 |

  <details><summary>raw data</summary>

  element `500309054` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Royle exclusive light pillar freeze (short)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500309006` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 - integrated beam damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 82% of current ATK of self |

  <details><summary>raw data</summary>

  element `500309055` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#8200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 - 3-hit smash damage — 30%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 70% of current ATK of self |

  <details><summary>raw data</summary>

  element `500309058` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7000\|2#0\|7#10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 - 3 smash screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500309059` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Royle light pillar screen shake*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `500309005` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Royle Exclusive 1 - Light Feather Fall light pillar damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 36% of current ATK of self |

  <details><summary>raw data</summary>

  element `500309061` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3600\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Royle Exclusive 1 - Light Feather Fall light pillar damage — 10%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current ATK of self |

  <details><summary>raw data</summary>

  element `500309000` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **LIGHT_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Royle Exclusive 1 - Light Feather Fall light pillar light resistance reduction — Reduce light resistance*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 7 s | -300 |

  <details><summary>raw data</summary>

  element `500309004` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Final] Royle Exclusive 1 - Falling Light Feathers light pillar Light attribute damage bonus — Increase Light attribute damage bonus*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 7 s | 500 |

  <details><summary>raw data</summary>

  element `500309003` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Royle Exclusive 1 - Light Feather Fall large light pillar damage — 30%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 10% of current ATK of self |

  <details><summary>raw data</summary>

  element `500309007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  </details>

- **Fx** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet generic skill screen shake (strong)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600015` (ConfigTFxElementParams) · combineType Coexist, combineNumber -1, elementType FxElement

  </details>

- **Freeze Frame** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pet universal skill Freeze (short)*

  | Lv | duration |
  |---|---|
  | 1 | none |

  <details><summary>raw data</summary>

  element `600024` (ConfigTFreezeFrameElementParams) · combineType Coexist, combineNumber -1, elementType FreezeFrameElement

  </details>

## Trait — Arena Trait

id `51020309` · JP 特性 · internal 耀光

Deals more DMG to enemies under crowd control. Reduces this Kibo's Max HP and increases DMG dealt by its Kibo Special Skill.

> Deals 30% more DMG to enemies under crowd control. Reduces own Max HP by 10% and increases Kibo Special Skill DMG by 20%.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Royle - suppression — Damage dealt to enemies in a controlled state increases by 38%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 3000 |

  <details><summary>raw data</summary>

  element `510309001` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Royle - HP decreased by 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -10% |

  <details><summary>raw data</summary>

  element `510309005` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1000\|2#0\|7#10000`

  </details>

- **SHOOT_DMGUP flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Royle - skill damage increased by 46%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 2000 |

  <details><summary>raw data</summary>

  element `510309006` (ConfigTChangePropertyElementParams) · combineType Block, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
