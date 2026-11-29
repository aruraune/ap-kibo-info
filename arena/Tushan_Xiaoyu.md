# Tushan Xiaoyu — Kibo Arena

JP 塗山小玉 · id `500640` · element Wind, Light · tier 0 · race Unique, Beast · role Support

[← Tushan Xiaoyu](../kibo/Tushan_Xiaoyu.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## 连续风刃 — Skill

id `5040051` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Fires a series of wind blades at the target, dealing Wind DMG.

> Fires 6 Wind Blades at the target in succession, dealing {0} of ATK as Wind DMG per 1 blade that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17.8% | 0% | 0% |
| 2 | 24.9% | 0% | 0% |
| 3 | 32% | 0% | 0% |
| 4 | 39.1% | 0% | 0% |
| 5 | 46.2% | 0% | 0% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `501001102` | Damage | 【擂台正式】火球-伤害 (20%-火属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## 5080051 — Skill

id `5080051` · element Light

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `508005101` | Damage | 【擂台】大光球-伤害 (160%-光属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16000\|2#0\|3#0\|7#10000` | `1#16000\|2#0\|3#0\|7#10000` | `1#16000\|2#0\|3#0\|7#10000` | `1#16000\|2#0\|3#0\|7#10000` | `1#16000\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Breath of Young Leaves — Arena Special Skill

id `50025901` · JP 若葉の息吹 · internal 蓬尾之息 · element Wood Attribute

Deals Wood DMG to enemies ahead and increases all allies' CRIT Rate. Also grants all allies 1 Wood Mark.

> Fires a beam of Wood energy in a cone, dealing up to {0} of ATK as Wood DMG. Also increases all allies' CRIT Rate by {1} for 16s. The bonus increases by {2} per 10% of this Kibo's base CRIT Rate, up to {3}. Grants all allies 1 Wood Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 20.2% | 0.9% | 0.5% | 4.5% |
| 2 | 24.2% | 0.9% | 0.6% | 5.4% |
| 3 | 30.4% | 0.9% | 0.8% | 6.8% |
| 4 | 36.4% | 0.9% | 1% | 8.1% |
| 5 | 40.4% | 0.9% | 1.2% | 9% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500259004` | Damage | 【正式】芊萝冠语-专属1-花语坠星 (35%-木属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1010\|2#0\|7#10000` | `1#1210\|2#0\|7#10000` | `1#1520\|2#0\|7#10000` | `1#1820\|2#0\|7#10000` | `1#2020\|2#0\|7#10000` |
| `500259021` | ChangeProperty | 【正式】蓬尾狐-暴击率提升 (6%) | 16 s | combineType Cover, combineNumber 1, frequency 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#514\|2#450\|7#10000\|8#90` | `1#643\|2#540\|7#10000\|8#90` | `1#843\|2#680\|7#10000\|8#90` | `1#1029\|2#810\|7#10000\|8#90` | `1#1157\|2#900\|7#10000\|8#90` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020259` · JP 特性 · internal 萝冠Ⅱ
