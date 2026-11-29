# Berserk Cabbird — Kibo Arena

JP 狂化キャバード · id `500538` · element Dark · tier 0 · race Unique, Feather · role 

[← Berserk Cabbird](../kibo/Berserk_Cabbird.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Spiritwood Shot — Skill

id `505001` · JP 霊木弾 · internal 灵木弹 · element Wood Attribute

Fires a Spiritwood Shot at the target, dealing Wood DMG.

> Fires 3 Spiritwood Shots at the target, dealing {0} of ATK as Wood DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 26% | 0% | 0% |
| 2 | 31.2% | 0% | 0% |
| 3 | 39% | 0% | 0% |
| 4 | 46.8% | 0% | 0% |
| 5 | 52% | 0% | 0% |

**Cooldown in the Kibo Arena:** 4.5 s · starts on cooldown for 1.5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701335` | Damage | 【正式】灵木弹-伤害 (35%-木属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#870\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1750\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Dancing Leaves — Skill

id `505002` · JP 舞い散る葉 · internal 飘叶散射 · element Wood Attribute

Continuously fires leaves into a rectangular area ahead, dealing Wood DMG.

> Continuously fires leaves into a rectangular area ahead, dealing total {0} of ATK as Wood DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 140% | 0% | 0% |
| 2 | 168% | 0% | 0% |
| 3 | 210% | 0% | 0% |
| 4 | 252% | 0% | 0% |
| 5 | 280% | 0% | 0% |

**Cooldown in the Kibo Arena:** 12 s · starts on cooldown for 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701336` | Damage | 【正式】飘叶散射-伤害 (7%-木属性-魔法) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#1550\|2#0\|3#0\|7#10000` | `1#1860\|2#0\|3#0\|7#10000` | `1#2330\|2#0\|3#0\|7#10000` | `1#2800\|2#0\|3#0\|7#10000` | `1#3110\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Leafwing Flurry — Arena Special Skill

id `50002404` · JP 葉ばたき乱舞 · internal 鸡飞叶跳 · element Wood Attribute

Attacks enemies for Wood DMG and grants all allies 1 Wood Mark.

> Drops from the air and rams enemies, dealing up to {0} of ATK as Wood DMG. Also grants all allies 1 Wood Mark.

| Lv | {0} |
|---|---|
| 1 | 364.8% |
| 2 | 437.7% |
| 3 | 547.2% |
| 4 | 656.4% |
| 5 | 729.3% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 6 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500024008` | Damage | 伤害元素 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#12160\|2#0\|7#10000` | `1#14590\|2#0\|7#10000` | `1#18240\|2#0\|7#10000` | `1#21880\|2#0\|7#10000` | `1#24310\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
