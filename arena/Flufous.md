# Flufous — Kibo Arena

JP フルーフォウス · id `500249` · element Lightning · tier 4 · race Unique, Beast · role Attack

[← Flufous](../kibo/Flufous.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Lightning Shot — Skill

id `5070012` · JP 雷弾 · internal 雷弹 · element Lightning

Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Overload Discharge — Arena Special Skill

id `50024905` · JP オーバーロード放電 · internal 过载放电 · element Lightning

Rams enemies and releases a field of lightning, dealing Lightning DMG.

> Charges enemies and releases lightning energy, dealing up to 562% of ATK as Lightning DMG to enemies.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Arena - Discharge - Electric Shock*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 182% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500249012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#18200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Arena - Discharge - Final Shock*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 198% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500249013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#19800\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Arena - Discharge - Ball Lightning*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 93% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500249014` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#9300\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): Arena - Discharge - Current*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 23.6% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500249015` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2360\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `5102249` · JP 特性 · internal 雷翼

Dealing DMG to enemies increases the Lightning DMG they take.

> Dealing DMG to an enemy increases the Lightning DMG that enemy takes by 20% for 10s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ELEC_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Lightning resistance reduced by 30%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -2000 |

  <details><summary>raw data</summary>

  element `510224902` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>
