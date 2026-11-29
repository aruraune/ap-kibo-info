# Owlnighter — Kibo Arena

JP ニィトール · id `500355` · element Dark · tier 4 · race Unique, Feather · role One Hit

[← Owlnighter](../kibo/Owlnighter.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Shadow Knockdown — Arena Special Skill

id `50035505` · JP 暗影の叩き落とし · internal 暗影下压 · element Dark

Repeatedly pounces on enemies and slams them, dealing Dark DMG.

> Leaps at enemies and slams them 3 times, dealing Dark DMG equal to 247% of ATK per 1 slam.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Owlnighter Night Cat Owl Shadow Slam Damage — 257%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 247% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500355004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#24700\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Owlnighter Night Cat Owl Shadow Slam Finishing Follow-up — 257%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 18% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500355006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#1800\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `510200355` · JP 特性 · internal 暗影威压

While on-field, increases CRIT Rate of allied Kibo on the field. While off-field, continuously restores this Kibo's Energy.

> While on-field, increases the CRIT Rate of allied Kibo on the field by 20%. While off-field, restores 25 Energy to self every second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **CRI flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Nightfall - All Kibo Crit Rate +20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1 s | 2000 |

  <details><summary>raw data</summary>

  element `510355001` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>
