# Gurumonk — Kibo Arena

JP グルマンク · id `500131` · element Lightning · tier 4 · race Unique, Beast · role Attack

[← Gurumonk](../kibo/Gurumonk.md) · [arena index](README.md)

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

## Great Ape's Scratch — Arena Special Skill

id `50013106` · JP 大猿のひっかき · internal 环影连击 · element Lightning

Attacks enemies repeatedly, dealing Lightning DMG.

> Claws enemies repeatedly, dealing up to 543% of ATK as Lightning DMG.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive—Ring-tailed Monkey Claw Strike (Weak) (Left) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 127% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500131011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12700\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive—Ring-tailed Monkey Claw Strike (Weak) (Right) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 129% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500131012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12900\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive—Ring-tailed Monkey Claw Strike (Strong) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 140% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500131013` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Exclusive—Ring-tailed Monkey Claw Strike (Strong) — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 147% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500131014` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#14700\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `5102131` · JP 特性 · internal 钢爪

Each time it deals DMG to an enemy, increases the Lightning DMG that enemy takes. Stacks.

> Each time it deals DMG, increases enemy Lightning DMG Taken by 2% (lasts 10s, max 10 stacks).

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ELEC_DEFENSE flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Lightning resistance decreased by 1%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 10 s | -200 |

  <details><summary>raw data</summary>

  element `510213102` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 10, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-200\|2#0\|7#10000`

  </details>
