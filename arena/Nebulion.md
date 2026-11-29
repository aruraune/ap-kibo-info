# Nebulion — Kibo Arena

JP ネビュリオン · id `500220` · element Dark, Lightning · tier 9 · race Unique, Beast · role Support

[← Nebulion](../kibo/Nebulion.md) · [arena index](README.md)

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

## Nebula Burst — Arena Special Skill

id `50022006` · JP ネビュラバースト · internal 星云冲锋 · element Dark

Fires nebula missiles and summons a dark vortex, repeatedly dealing Dark DMG to enemies and increasing their DMG Taken.

> Fires 10 missiles from a nebula, dealing Dark DMG equal to 57% of ATK per 1 missile and increasing enemy DMG Taken by 20% for 12s. Then turns the nebula into a dark vortex and sends it forward, dealing up to 223% of ATK as Dark DMG.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Pet Nebulion Nebula Barrage Black Hole Collision Continuous Damage — 5%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 96% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500220025` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#9600\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Pet Nebulion Nebula Barrage Damage — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 57% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500220027` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5700\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Pet Nebulion Nebula Barrage Black Hole Final Explosion — 40%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 127% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500220030` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#12700\|2#0\|7#10000`

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Nebulion - Special Skill - Increase Enemy Damage Taken — 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 12 s | -2000 |

  <details><summary>raw data</summary>

  element `500220031` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `5102220` · JP 特性 · internal 星云身躯

While on-field, increases DMG taken by all enemies. Continuously restores this Kibo's Energy while off-field.

> While on-field, increases DMG Taken by all enemies by 20%. While off-field, restores 25 Energy to self every second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Increase enemy damage taken by 20%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | -2000 |

  <details><summary>raw data</summary>

  element `510222002` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>
