# Royle — Kibo Arena

JP ロイレー · id `500309` · element Light · tier 5 · race Unique, Beast · role Attack

[← Royle](../kibo/Royle.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Radiant Combo — Arena Special Skill

id `50030906` · JP 光耀連撃 · internal 光耀连袭 · element Light

Rains beams down on enemies, dealing Light DMG and increasing their Light DMG Taken.

> Fires multiple piercing beams at the target area in succession, dealing up to 486% of ATK as Light DMG. Increases enemy Light DMG Taken by 20% for 16s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500309054` | ChangeProperty | 【正式】洛伊莱专属1-光羽飘落光柱光属性减抗 (降低光属性抗性) | 16 s | combineType Cover, combineNumber 1, attributeID LIGHT_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-2000\|2#0\|7#10000` |
| `500309055` | Damage | 【正式】专属1-集成光束伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8200\|2#0\|7#10000` |
| `500309058` | Damage | 【正式】专属1 - 3砸伤害 (30%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#7000\|2#0\|7#10000` |
| `500309061` | Damage | 【正式】洛伊莱专属1-光羽飘落光柱伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3600\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020309` · JP 特性 · internal 耀光

Deals more DMG to enemies under crowd control. Reduces this Kibo's Max HP and increases DMG dealt by its Kibo Special Skill.

> Deals 30% more DMG to enemies under crowd control. Reduces own Max HP by 10% and increases Kibo Special Skill DMG by 20%.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510309001` | ChangeProperty | 【擂台】洛伊莱-压制 (对处于控制状态下的敌人造成伤害增加38%) | -0.001 s | combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#3000\|2#0\|7#10000` |
| `510309005` | ChangeProperty | 【擂台】洛伊莱-生命值下降10% | -0.001 s | combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement | `1#-1000\|2#0\|7#10000` |
| `510309006` | ChangeProperty | 【擂台】洛伊莱-特技伤害提升46% | -0.001 s | combineType Block, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
