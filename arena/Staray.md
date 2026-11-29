# Staray — Kibo Arena

JP メテオール · id `500068` · element Water Attribute · tier 4 · race Unique, Scale · role Attack

[← Staray](../kibo/Staray.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Water Bomb — Skill

id `5020013` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Burst Flow — slot 3

id `50006807` · JP バーストフロー · internal 水流激涌 · element Water Attribute

For a short time, changes its attack to a continuous jet of water ahead, dealing Water DMG to enemies hit.

> For 13s, changes its attack to firing successive Water Pillars ahead, dealing {0} of ATK as Water DMG to enemies hit.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 74.9% | 823.6% |

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Staray Water Surge finishing explosion*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 50% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500068006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Staray Water Surge continuous attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 30% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500068007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Staray Water Surge continuous attack long knock-up*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0 |

  <details><summary>raw data</summary>

  element `500068008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#0\|2#0\|7#10000`

  </details>

## Burst Flow — Arena Special Skill

id `50006805` · JP バーストフロー · internal 水流激涌 · element Water Attribute

For a short time, changes its attack to a continuous jet of water ahead, dealing Water DMG and inflicting "Armor Break" on enemies hit. Can stack. "Armor Break": Increases the target's DMG Taken.

> For 12s, changes its attack to firing successive Water Pillars ahead, dealing Water DMG equal to 140% of ATK to enemies hit. Also applies 1 stack of "Armor Break" (max 150 stacks, lasts 15s). "Armor Break": The target takes 1% more DMG.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Staray Water Surge finishing explosion*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 50% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500068006` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#5000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Staray Water Surge continuous attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 30% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500068007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Staray Water Surge continuous attack long knock-up*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 0 |

  <details><summary>raw data</summary>

  element `500068008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#0\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020068` · JP 特性 · internal 星鳍

Increases this Kibo's ATK each time it deals DMG to an enemy. Can stack.

> Each time it deals DMG to an enemy, increases own ATK by 5%. Each stack lasts 3s. Max 8 stacks.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **ATK +%** · re-apply: coexist (共存)
  *Developer note (machine-translated): Hitting an enemy increases attack — Attack increased by 3%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 3 s | 5% |

  <details><summary>raw data</summary>

  element `510200681` (ConfigTChangePropertyElementParams) · combineType Coexist, combineNumber 8, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#500\|2#0\|7#10000`

  </details>
