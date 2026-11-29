# Azaley — Kibo Arena

JP アザレイ · id `500490` · element Lightning · tier 5 · race Unique, Beast · role Attack

[← Azaley](../kibo/Azaley.md) · [arena index](README.md)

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

## Lightning Flash — Arena Special Skill

id `50049004` · JP 雷閃 · internal 雷闪 · element Lightning

Calls down lightning on the target, dealing Lightning DMG.

> Channels lightning and calls down 1 bolt on the target, dealing area damage of up to 537% of ATK as Lightning DMG to enemies.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Azaley Thunder First Strike — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 537% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500490004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#53700\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive - Azaley Thunder multi-hit — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 193% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500490005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#19300\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `5102168` · JP 特性 · internal 霆羽

On first deployment, increases own CRIT Rate and CRIT DMG.

> On first deployment, increases own CRIT Rate by 10% and CRIT DMG by 20% for 15s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Crit increase 15%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 1000 |

  <details><summary>raw data</summary>

  element `510216802` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#1000\|2#0\|7#10000`

  </details>

- **CRI_DMG flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Crit damage increase 50%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 15 s | 2000 |

  <details><summary>raw data</summary>

  element `510216803` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
