# Frogremi — Kibo Arena

JP フログレーミ · id `500370` · element Wind, Lightning · tier 4 · race Unique, Molt · role Support

[← Frogremi](../kibo/Frogremi.md) · [arena index](README.md)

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

## Tempest Register — Arena Special Skill

id `50037004` · JP 暴風の音域 · internal 风暴音域 · element Wind

Plays a tune that continuously restores HP and Energy to allied Kibo on the field.

> Plays music for 5s. Every 1s, restores HP to allied Kibo on the field equal to 2% of this Kibo's Max HP and restores 15 Energy. When the music ends, restores additional HP equal to 5% of this Kibo's Max HP and 55 Energy to allied Kibo on the field.

*11111111111111111111*

**Cooldown in the Kibo Arena:** 6.8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive-Recovery-Small — 0.8%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2% of current Max HP of self |

  <details><summary>raw data</summary>

  element `500370019` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Recovery - Final — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 5% of current Max HP of self |

  <details><summary>raw data</summary>

  element `500370020` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 104 `(self.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#500\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Exclusive 1-Energy gain*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 1500% |

  <details><summary>raw data</summary>

  element `500370010` (ConfigTSpElementParams) · combineType Cover, combineNumber 1, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#15\|2#0\|7#10000`

  </details>

- **Sp** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Exclusive 1-Energy gain-Final*

  | Lv | duration | cooldown change (SetCoolDown) |
  |---|---|---|
  | 1 | none | 5500% |

  <details><summary>raw data</summary>

  element `500370011` (ConfigTSpElementParams) · combineType Cover, combineNumber 1, elementType SpElement

  cooldown change (SetCoolDown): formula 5 `A`

  Lv1: valueParam `1#55\|2#0\|7#10000`

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Immunity Buff — Immune to the energy element of its own ultimate*

  | Lv | duration |
  |---|---|
  | 1 | 7 s |

  <details><summary>raw data</summary>

  element `500370021` (ConfigTImmuneElementParams) · combineType Cover, exitBattleClear True, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

## Trait — Arena Trait

id `51020370` · JP 特性 · internal 演奏

Increases Wind and Lightning DMG of allied Kibo on the field. Continuously restores own Energy while off-field.

> Increases the Wind and Lightning DMG of allied Kibo on the field by 20% each. While off-field, restores 25 Energy to self every second.

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger*
  - then applies element `510202468`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510202466` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **SPR_SEC_BACK flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Charge - (All field) Restore energy per second while in hand — 25 points per second*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 25 |

  <details><summary>raw data</summary>

  element `510202463` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  </details>

- **Trigger** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Charge trigger 2*
  - then applies element `510202463`

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510202467` (ConfigTTriggerElementParams) · combineType Cover, elementType TriggerElement

  </details>

- **Immune** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Immune to Charge*

  | Lv | duration |
  |---|---|
  | 1 | 1 s |

  <details><summary>raw data</summary>

  element `510202468` (ConfigTImmuneElementParams) · combineType Cover, elementType ImmuneElement

  duration: formula 5 `A` (ms)

  </details>

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Soundfrog - area detection adds buff — Wind and Lightning attribute damage increased by 15%*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `510203701` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

- **WIND_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Soundfrog - Trait increases Wind element damage — Increase 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 2000 |

  <details><summary>raw data</summary>

  element `510203702` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 1, attributeID WIND_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

- **ELEC_SHOOTDMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Soundfrog - Trait increases Thunder element damage — Increase 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 2000 |

  <details><summary>raw data</summary>

  element `510203703` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber 1, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
