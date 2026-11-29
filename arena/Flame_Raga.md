# Flame Raga — Kibo Arena

JP フレイムラーガ · id `500814` · element Fire Attribute, Earth · tier 5 · race Unique, Beast · role One Hit

[← Flame Raga](../kibo/Flame_Raga.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Roiling Blaze — Arena Special Skill

id `50081404` · JP 烈焔滾々 · internal 烈焰滚滚 · element Fire Attribute, Earth

Rolls into enemies, dealing Fire DMG and inflicting "Burn". "Burn": Deals Fire DMG to the target every 1s.

> Rolls into enemies and doubles back, dealing up to 360% of ATK as Fire DMG. Finishes by leaping up and slamming down, dealing Fire DMG equal to 336% of ATK to enemies in range and inflicting "Burn" for 16s. "Burn": Deals Fire DMG equal to 4% of the source's ATK every second.

**Cooldown in the Kibo Arena:** 7 s

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Charge damage — 15%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 360% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500814008` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#36000\|2#0\|7#10000`

  </details>

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Jump smash damage — 20%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 336% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500814009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#33600\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `5102814` · JP 特性 · internal 火焰表皮

Deals more DMG to enemies afflicted with "Burn". "Burn": Deals Fire DMG every 1s.

> Deals 50% more DMG to enemies afflicted with "Burn". "Burn": Deals Fire DMG equal to 4% of the inflicter's ATK every second.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SHOOT_DMGUP flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Damage dealt to enemies in Burning state increased by 50%;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 5000 |

  <details><summary>raw data</summary>

  element `510281401` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#5000\|2#0\|7#10000`

  </details>
