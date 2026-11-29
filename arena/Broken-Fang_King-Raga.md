# Broken-Fang King-Raga — Kibo Arena

JP 断牙キングラーガ · id `500613` · element Lightning, Earth · tier 0 · race Unique, Beast · role 

[← Broken-Fang King-Raga](../kibo/Broken-Fang_King-Raga.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Raging Thunder Strike — Skill

id `507002` · JP 怒雷の閃撃 · internal 惊雷闪击 · element Lightning

Charges forward, dealing Lightning DMG to enemies in the area.

> Charges forward, dealing {0} of ATK as Lightning DMG to enemies in the area.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.2% | 0% | 0% |
| 3 | 59% | 0% | 0% |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.7% | 0% | 0% |

**Cooldown in the Kibo Arena:** 4.5 s · starts on cooldown for 1.5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701380` | Damage | 【正式】惊雷闪击-伤害 (35%-雷属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5900\|2#0\|3#0\|7#10000` | `1#7080\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Lightning Strike — Skill

id `507003` · JP 落雷 · element Lightning

**Cooldown in the Kibo Arena:** 12 s · starts on cooldown for 2.5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701381` | Damage | 【正式】落雷-伤害 (35%-雷属性-魔法) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#4370\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#6560\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#8740\|2#0\|3#0\|7#10000` |
| `50701400` | Damage | 【正式】落雷-伤害 (35%-雷属性-魔法) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#4370\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#6560\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#8740\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Boar King's Rush — Arena Special Skill

id `50023101` · JP 猪王の猛進撃 · internal 霸主奔袭 · element Lightning

Keeps charging forward and attacking enemies, dealing Lightning DMG. Also increases Lightning DMG dealt by all allies.

> Fires 1 lightning strike ahead, dealing {0} of ATK as Lightning DMG. Then charges forward wreathed in lightning, dealing up to {1} of ATK as Lightning DMG. Also increases Lightning DMG dealt by all allies by {2} for 16s. The increase rises by {3} per 100 of this Kibo's base EX Power, up to {4}.

| Lv | {0} | {1} | {2} | {3} | {4} |
|---|---|---|---|---|---|
| 1 | 232% | 1160% | 2.1% | 0.6% | 10.5% |
| 2 | 278.3% | 1391.5% | 2.1% | 0.7% | 12.6% |
| 3 | 347.9% | 1739.5% | 2.1% | 0.9% | 15.8% |
| 4 | 417.5% | 2087.5% | 2.1% | 1.1% | 18.9% |
| 5 | 463.9% | 2319.5% | 2.1% | 1.3% | 21% |

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 6 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500231001` | Damage | 500231001 (专属) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#23200\|2#0\|7#10000` | `1#27830\|2#0\|7#10000` | `1#34790\|2#0\|7#10000` | `1#41750\|2#0\|7#10000` | `1#46390\|2#0\|7#10000` |
| `500231012` | ChangeProperty | 【正式】专属1-雷伤提高（超限） | 16 s | combineType Cover, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#5600\|2#1050\|7#10000\|8#210` | `1#7000\|2#1260\|7#10000\|8#210` | `1#9133\|2#1580\|7#10000\|8#210` | `1#11200\|2#1890\|7#10000\|8#210` | `1#12600\|2#2100\|7#10000\|8#210` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020231` · JP 特性 · internal 静电表皮

Increases this Kibo's CRIT Rate. The first time HP drops below 50%, gains a shield, increases this Kibo's CRIT Rate further, and reduces DMG taken. Continuously restores this Kibo's Energy while off-field.

> Increases own CRIT Rate by 5%. The first time own HP drops below 50%, gains a shield equal to 10% of Max HP for 10s. Also gains another 5% CRIT Rate and takes 5% less DMG. While off-field, restores 25 own Energy per second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510202311` | ChangeProperty | 【擂台】铁鬃霸主-野性迸发-基础暴击提升 (暴击率提升10%) | -0.001 s | combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#500\|2#0\|7#10000` |
| `510202313` | Shield | 【擂台】铁鬃霸主-血量低于50%触发护盾 (10%护盾) | n/a | combineType Coexist, combineNumber -1, elementType ShieldElement | `1#1000\|2#10000\|7#10000` |
| `510202314` | ChangeProperty | 【擂台】铁鬃霸主-血量低于50%额外暴击 (5%) | -0.001 s | combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#500\|2#0\|7#10000` |
| `510202315` | ChangeProperty | 【擂台】铁鬃霸主-血量低于50%额外减伤 (5%) | -0.001 s | combineType Cover, combineNumber 1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement | `1#500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
