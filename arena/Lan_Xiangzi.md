# Lan Xiangzi — Kibo Arena

JP 蘭香子 · id `198003` · element Dark, Ice · tier 0 · race  · role  · not released

[← Lan Xiangzi](../kibo/Lan_Xiangzi.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Windblade Flurry — Trait

id `504005` · JP 風刃連撃 · internal 连续风刃 · element Wind

Fires a series of wind blades at the target, dealing Wind DMG.

> Fires 6 Wind Blades at the target in succession, dealing {0} of ATK as Wind DMG per 1 blade that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 29.1% | 0% | 0% |
| 2 | 35% | 0% | 0% |
| 3 | 43.7% | 0% | 0% |
| 4 | 52.4% | 0% | 0% |
| 5 | 58.3% | 0% | 0% |

**Cooldown in the Kibo Arena:** 15 s · starts on cooldown for 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701306` | Damage | 【正式】连续风刃-伤害 (17%-风属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2910\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#5830\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Shadow Might — Trait

id `509002` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing {0} of ATK as Dark DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 52.4% | 0% | 0% |
| 2 | 62.9% | 0% | 0% |
| 3 | 78.7% | 0% | 0% |
| 4 | 94.4% | 0% | 0% |
| 5 | 104.9% | 0% | 0% |

**Cooldown in the Kibo Arena:** 12 s · starts on cooldown for 2.5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701354` | Damage | 【正式】暗魂影爆阵-伤害 (35%-暗属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5240\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#9440\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Shadow Claw Strike — Arena Special Skill

id `50036001` · JP 暗影の爪撃 · internal 暗影爪袭 · element Dark

Increases this Kibo's CRIT Rate and that of its Dark partner. Then repeatedly attacks enemies for Dark DMG and restores this Kibo's HP. Also inflicts "Laceration" on enemies. "Laceration": Deals Non-elemental DMG to the target every 1s.

> Increases own CRIT Rate and that of its Dark partner by {0} for 16s. The bonus rises by {1} per 100 of this Kibo's base ATK, up to {2}. Claws enemies for up to {3} of ATK as Dark DMG, then dives from the air for up to {4} of ATK as Dark DMG. The dive inflicts "Laceration" on hit. Also restores own HP equal to {5} of ATK. "Laceration": Deals Non-elemental DMG equal to {6} of the source Kibo's ATK every 1s (max 3 stacks, lasts 30s).

| Lv | {0} | {1} | {2} | {3} | {4} | {5} | {6} |
|---|---|---|---|---|---|---|---|
| 1 | 1.5% | 0.2% | 7.5% | 501.6% | 501.6% | 100% | 2% |
| 2 | 1.5% | 0.3% | 9% | 601.8% | 602% | 100% | 2% |
| 3 | 1.5% | 0.4% | 11.3% | 752.4% | 752.4% | 100% | 2% |
| 4 | 1.5% | 0.5% | 13.5% | 903% | 902.8% | 100% | 2% |
| 5 | 1.5% | 0.5% | 15% | 1003.2% | 1003.2% | 100% | 2% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500360001` | Damage | 蝙蝠-快速三连抓-爪击1(宠物） (15、击退2) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8360\|2#0\|7#10000` | `1#10030\|2#0\|7#10000` | `1#12540\|2#0\|7#10000` | `1#15050\|2#0\|7#10000` | `1#16720\|2#0\|7#10000` |
| `500360004` | Damage | 快速三连抓-砸地 (15、击飞3) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12540\|2#0\|7#10000` | `1#15050\|2#0\|7#10000` | `1#18810\|2#0\|7#10000` | `1#22570\|2#0\|7#10000` | `1#25080\|2#0\|7#10000` |
| `500360303` | Damage | 【正式】流血伤害 | n/a | combineType Cover, elementType DamageElement | `1#4920\|2#0\|7#10000` | `1#5910\|2#0\|7#10000` | `1#7380\|2#0\|7#10000` | `1#8860\|2#0\|7#10000` | `1#9850\|2#0\|7#10000` |
| `500360329` | Damage | 蝙蝠-吸血 (吸血) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#10000` | `1#10000` | `1#10000` | `1#10000` | `1#10000` |
| `500360330` | ChangeProperty | 专属暴击率增加 (暴击率增加) | 16 s | combineType Cover, combineNumber -1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#2308\|2#750\|7#10000\|8#150` | `1#2885\|2#900\|7#10000\|8#150` | `1#3769\|2#1130\|7#10000\|8#150` | `1#4615\|2#1350\|7#10000\|8#150` | `1#5192\|2#1500\|7#10000\|8#150` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
