# Seresha — Kibo Arena

JP セレーシャ · id `500537` · element Wood Attribute, Light · tier 8 · race Fantasy, Spirit · role Healing

[← Seresha](../kibo/Seresha.md) · [arena index](README.md)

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

## Bountiful Field — Arena Special Skill

id `50053705` · JP 豊穣領域 · internal 丰收领域 · element Light

Creates a field of abundance, continuously restoring HP to allied Kibo inside and increasing their Wood and Light DMG.

> Creates a field of abundance for 8s. Every 1s, restores 2% of each allied Kibo's Max HP to that Kibo while inside. Increases the Wood and Light DMG dealt by allied Kibo inside by 20% each.

**Cooldown in the Kibo Arena:** 13.8 s

**Effects** (amounts = the game's formula for that level; *current* / *base* = which value of the stat the formula reads; *self* / *target* / *source* are the game's names for the units involved)

- **Area** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] [Goddess of Harvest] - Golden Domain*

  | Lv | duration |
  |---|---|
  | 1 | 8 s |

  <details><summary>raw data</summary>

  element `500537008` (ConfigTAreaElementParams) · combineType Cover, elementType Area

  </details>

- **Buff** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Goddess of Harvest - Domain BUFF - Kibo effect*

  | Lv | duration |
  |---|---|
  | 1 | -1 (as stored) |

  <details><summary>raw data</summary>

  element `500537010` (ConfigTBuffElementParams) · combineType Block, combineNumber -1, elementType BuffElement

  </details>

- **Damage** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Harvest Goddess - Domain healing*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 2% of current Max HP of target |

  <details><summary>raw data</summary>

  element `500537011` (ConfigTDamageElementParams) · combineType Block, elementType DamageElement

  damage: formula 108 `(target.MAXHP[0]*A)/10000`

  Lv1: valueParam `1#200\|2#0`

  </details>

- **WOOD_SHOOTDMGUP flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Harvest Goddess - Domain - Wood DMG increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 2000 |

  <details><summary>raw data</summary>

  element `500537012` (ConfigTChangePropertyElementParams) · maxCount 999999, combineType Block, combineNumber 1, attributeID WOOD_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0`

  </details>

- **LIGHT_SHOOTDMGUP flat +** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Harvest Goddess - Domain - Light DMG increase*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 2000 |

  <details><summary>raw data</summary>

  element `500537013` (ConfigTChangePropertyElementParams) · maxCount 999999, combineType Block, combineNumber 1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0`

  </details>

## Trait — Arena Trait

id `51020537` · JP 特性 · internal 丰饶

Increases this Kibo's Healing Bonus and reduces this Kibo's Max HP. Continuously restores this Kibo's Energy while off-field.

> Increases own Healing Bonus by 30% and reduces Max HP by 10%. While off-field, restores 25 own Energy per second.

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

- **MAXHP +%** · re-apply: block (阻挡)
  *Developer note (machine-translated): [Arena] Koresha - Passive - HP decrease — 10%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | -10% |

  <details><summary>raw data</summary>

  element `510205371` (ConfigTChangePropertyElementParams) · combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#-1000\|2#0`

  </details>

- **SHOOT_HEALUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Koresha - Passive - Healing effect increase — 42%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -1 (as stored) | 3000 |

  <details><summary>raw data</summary>

  element `510205372` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#3000\|2#0`

  </details>
