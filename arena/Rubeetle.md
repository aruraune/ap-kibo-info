# Rubeetle — Kibo Arena

JP ルビートル · id `500139` · element Fire Attribute, Earth · tier 4 · race Unique, Molt · role Support

[← Rubeetle](../kibo/Rubeetle.md) · [arena index](README.md)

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

## Red Crystal Shot — Arena Special Skill

id `50013905` · JP 赤晶弾 · internal 赤晶飞射 · element Fire Attribute

Fires red crystal shards ahead, dealing Fire DMG. Also reduces this Kibo's DMG Taken for a short time.

> Fires 6 red crystal shards forward, dealing Fire DMG equal to 34% of ATK per 1 shard. Reduces own DMG Taken by 20% for 16s.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rubeetle - Exclusive 1 - Explosion Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 34% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500139009` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3400\|2#0\|7#10000`

  </details>

- **SUFFER_DMGDOWN flat +** · re-apply: overwrite (覆盖)
  *Developer note (machine-translated): Rubeetle - Arena - Flame Crystal Sacrifice - Damage Reduction — Damage reduction*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | 16 s | 2000 |

  <details><summary>raw data</summary>

  element `500139012` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Cover, combineNumber -1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#2000\|2#0\|7#10000`

  </details>

## Trait — Arena Trait

id `51020140` · JP 特性 · internal 宝石身躯

Each time it takes DMG, reduces its subsequent DMG Taken. Can stack.

> Each time it takes DMG, reduces subsequent DMG Taken by 0.5% (max 50 stacks).

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **SUFFER_DMGDOWN flat +** · re-apply: stack (叠加)
  *Developer note (machine-translated): Firm Shield — Damage taken increases damage reduction by 0.5%, stacks up to 50 times;*

  | Lv | duration | amount |
  |---|---|---|
  | 1 | -0.001 s | 50 |

  <details><summary>raw data</summary>

  element `510201401` (ConfigTChangePropertyElementParams) · maxCount -1, combineType Overlying, combineNumber 50, attributeID SUFFER_DMGDOWN, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement

  amount: formula 5 `A`

  Lv1: valueParam `1#50\|2#0\|7#10000`

  </details>
