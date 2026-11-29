# Crimzol — Kibo Arena

JP クリムゾル · id `500140` · element Fire Attribute, Earth · tier 4 · race Unique, Molt · role Support

[← Crimzol](../kibo/Crimzol.md) · [arena index](README.md)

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

## Flame Crystal Bombardment — Arena Special Skill

id `50014005` · JP 焔晶爆撃 · internal 炎晶爆袭 · element Fire Attribute

Fires red crystal shards ahead. They explode on landing, dealing Fire DMG. Also reduces own DMG Taken for a short time.

> Scatters 12 flame crystal shards around self, dealing Fire DMG equal to 34% of ATK per 1 shard. Reduces own DMG Taken by 20% for 16s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500140014` | Damage | 【擂台】炎晶蛮-专属1-爆炸伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3400\|2#0\|7#10000` |
| `500140016` | ChangeProperty | 【擂台】炎晶蛮-专属1-炎晶舍身-减伤 (减伤) | 16 s | maxCount -1, combineType Cover, combineNumber -1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020140` · JP 特性 · internal 宝石身躯

Each time it takes DMG, reduces its subsequent DMG Taken. Can stack.

> Each time it takes DMG, reduces subsequent DMG Taken by 0.5% (max 50 stacks).

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510201401` | ChangeProperty | 坚盾 (受到伤害提升0.5%伤害减免，最多叠加50层；) | -0.001 s | maxCount -1, combineType Overlying, combineNumber 50, attributeID SUFFER_DMGDOWN, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#50\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
