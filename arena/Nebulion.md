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

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500220025` | Damage | 【擂台】宠物星云伊欧 星云连弹 黑洞碰撞连续伤害 (5%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#9600\|2#0\|7#10000` |
| `500220027` | Damage | 【擂台】宠物星云伊欧 星云连弹 伤害 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5700\|2#0\|7#10000` |
| `500220030` | Damage | 【擂台】宠物星云伊欧 星云连弹 黑洞最终爆炸 (40%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12700\|2#0\|7#10000` |
| `500220031` | ChangeProperty | 【擂台】星云伊欧-特技-使敌方受伤增加 (20%) | 12 s | maxCount -1, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#-2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `5102220` · JP 特性 · internal 星云身躯

While on-field, increases DMG taken by all enemies. Continuously restores this Kibo's Energy while off-field.

> While on-field, increases DMG Taken by all enemies by 20%. While off-field, restores 25 Energy to self every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510222002` | ChangeProperty | 使敌方受伤增加20% | -0.001 s | maxCount -1, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement | `1#-2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
