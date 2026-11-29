# Rubitz — Kibo Arena

JP ルビッツ · id `500138` · element Fire Attribute, Earth · tier 4 · race Unique, Molt · role Support

[← Rubitz](../kibo/Rubitz.md) · [arena index](README.md)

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

## Gem Shot — Arena Special Skill

id `50013805` · JP 宝石弾 · internal 宝石飞射 · element Fire Attribute

Fires gemstone shards ahead, dealing Fire DMG.

> Fires 3 ruby shards ahead, dealing Fire DMG equal to 34% of ATK per 1 shard.

**Effects** (battle config; amounts are the game formula for that level, stats named as in the formula: `ATK[0] of self` etc.)

- **Damage** · re-apply: coexist (共存)
  *Developer note (machine-translated): [Arena] Rubitz - Exclusive 1 - Explosion Damage — 35%*

  | Lv | duration | damage |
  |---|---|---|
  | 1 | none | 34% of ATK[0] of self |

  <details><summary>raw data</summary>

  element `500138011` (ConfigTDamageElementParams) · combineType Coexist, combineNumber -1, elementType DamageElement

  damage: formula 2 `(self.ATK[0]*(A*(10000+IF(source.HERO_GRADE>=1,Q,0)+IF(source.HERO_GRADE>=2,R,0)+IF(source.HERO_GRADE>=4,S,0)+IF(source.HERO_GRADE>=6,U,0))/10000))/10000`

  Lv1: valueParam `1#3400\|2#0\|7#10000`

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
