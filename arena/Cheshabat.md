# Cheshabat — Kibo Arena

JP チェシャバット · id `500181` · element Dark · tier 4 · race Fantasy, Spirit · role Support

[← Cheshabat](../kibo/Cheshabat.md) · [arena index](README.md)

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

## Tremor Sound Wave — Arena Special Skill

id `50018105` · JP 激震の音波 · internal 汹涌音波 · element Dark

Releases a sound wave that deals Dark DMG to enemies and increases the Dark DMG they take.

> Releases a sound wave, dealing up to 428% of ATK as Dark DMG to enemies ahead and increasing the Dark DMG they take by 20% for 16s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **DARK_DEFENSE flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Dark element resistance down 2 — Dark element resistance down [9.00%], lasts 16 seconds*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | -2000 |

  <details><summary>raw data</summary>

  element `540067` (ConfigTChangePropertyElementParams) · combineType Cover, attributeID DARK_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#-2000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 Surging Sound Wave finisher first hit*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 74% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500181007` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#7400\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 Surging Sound Wave finisher*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 102% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500181009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#10200\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 Surging Sound Wave continuous attack L*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 63% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500181011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#6300\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Final] Exclusive 1 Surging Sound Wave continuous attack R*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 24.27% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500181012` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#2427\|2#0\|7#10000`

  </details>

- **SPGETUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): [Arena] Smiling Bat - Energy Fullness - energy regen boost effect — Energy regen efficiency increased 43%*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 1.5 s | 0.2 |

  <details><summary>raw data</summary>

  element `510181001` (ConfigTChangePropertyElementParams) · combineType Cover, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement

  amount: formula 3 `A/10000`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020181` · JP 特性 · internal 蝠翼

While on-field, increases Energy Recovery Efficiency of allied Dark Kibo. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> While on-field, increases Energy Recovery Efficiency of allied Dark Kibo by 20%. While off-field, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.
