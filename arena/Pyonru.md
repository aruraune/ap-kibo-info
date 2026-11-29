# Pyonru — Kibo Arena

JP ピョンルー · id `500066` · element Water Attribute · tier 4 · race Unique, Scale · role Attack

[← Pyonru](../kibo/Pyonru.md) · [arena index](README.md)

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

## Flow Shot — slot 3

id `50006607` · JP フローショット · internal 水流射击 · element Water Attribute

For a short time, changes its attack to a continuous jet of water ahead, dealing Water DMG to enemies hit.

> For 12s, attacks become a continuous jet of water, dealing {0} of ATK as Water DMG to enemies hit.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 74.9% | 823.6% |

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pyonru Water Jet sustained attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 40% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500066004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pyonru Water Jet finishing explosion*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 76% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500066005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7600\|2#0\|7#10000`

  </details>

## Flow Shot — Arena Special Skill

id `50006605` · JP フローショット · internal 水流射击 · element Water Attribute

For a short time, changes its attack to a continuous jet of water ahead, dealing Water DMG and inflicting "Armor Break" on enemies hit. Can stack. "Armor Break": Increases the target's DMG Taken.

> For 9s, attacks continuously fire Water Pillars forward, dealing Water DMG equal to 116% of ATK to enemies hit. Also inflicts 1 stack of "Armor Break" for 15s, up to 150 stacks. "Armor Break": The bearer takes 1% more DMG.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pyonru Water Jet sustained attack*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 40% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500066004` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#4000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Pyonru Water Jet finishing explosion*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 76% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500066005` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7600\|2#0\|7#10000`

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
