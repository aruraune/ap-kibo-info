# Cobaltag — Kibo Arena

JP コボルターグ · id `500715` · element Ice, Earth · tier 4 · race Unique, Beast · role Support

[← Cobaltag](../kibo/Cobaltag.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal 冰锥 · element Ice

Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Cobaltag rotation — Arena Special Skill

id `50071504` · JP コボルターグの回旋 · internal 蓝晶旋转 · element Ice

Attacks enemies, dealing Ice DMG and inflicting "Freeze". "Freeze": The target cannot act.

> Spins forward, attacking and releasing icicles. Deals up to 407% of ATK as Ice DMG to enemies hit. Icicles linger on the ground for 5s. On hit, each icicle deals Ice DMG equal to 182% of ATK and inflicts "Freeze" for 3s. "Freeze": The bearer cannot act.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500715022` | Damage | 【擂台】蓝晶刺冲撞-伤害 | n/a | combineType Cover, elementType DamageElement | `1#16500\|2#0\|7#10000` |
| `500715023` | Damage | 【擂台】尖刺发射-伤害 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#18200\|2#0\|7#10000` |
| `500715025` | Damage | 【擂台】蓝晶刺冲撞-爆伤害 | n/a | combineType Cover, elementType DamageElement | `1#24200\|2#0\|7#10000` |
| `500715026` | ChangeProperty | 【擂台】冰刺降攻debuff | 10 s | combineType Cover, combineNumber 3, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#-500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020715` · JP 特性 · internal 冰刺护甲

When taking DMG, deals Ice DMG to nearby enemies and inflicts "Frostbite". "Frostbite": Reduces the target's Healing Received. Stacks.

> When taking DMG, deals Ice DMG equal to 50% of ATK to nearby enemies and inflicts 5 stacks of "Frostbite". Can trigger up to 1 time every 5s. "Frostbite": Reduces the bearer's Healing Received by 1.6% per 1 stack. Lasts 12s, max 50 stacks.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510203563` | ChangeProperty | 【擂台】寒冷-受治疗效果降低 (1%) | 12 s | maxCount -1, combineType Overlying, combineNumber 50, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement | `1#-160\|2#0\|7#10000` |
| `510207152` | Shield | 【擂台】蓝晶刺-共鸣之盾-加护盾 (5%生命上限护盾) | n/a | combineType Cover, combineNumber -1, elementType ShieldElement | `1#600\|2#10000\|7#10000` |
| `510207154` | Damage | 【擂台】蓝晶刺-特性冰刺爆炸伤害 (50%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
