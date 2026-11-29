# Maewolf — Kibo Arena

JP メーウルフ · id `500601` · element Earth · tier 4 · race Unique, Beast · role Attack

[← Maewolf](../kibo/Maewolf.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Rock Spike — Skill

id `5060011` · JP 岩錐 · internal 岩锥 · element Earth

Fires 3 stone spikes in succession, dealing Earth DMG to enemies.

> Fires 3 stone spikes forward in succession, dealing Earth DMG equal to 20% of ATK per 1 spike to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `506001101` | Damage | 【擂台】岩锥-伤害 (20%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Cross Assault — Arena Special Skill

id `50060104` · JP クロスアサルト · internal 十字强袭 · element Earth

Whips up dust and ambushes enemies for Earth DMG, inflicting "Feast" for 10s. "Feast": When the target is near defeat, restores HP to the nearest opposing Kibo.

> Whips up dust to strike enemies ahead, dealing up to 678% of ATK as Earth DMG. Also inflicts "Feast" for 10s. "Feast": When the bearer is near death, restores HP to the nearest enemy Kibo equal to 25% of that Kibo's Max HP.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500601010` | Damage | 【擂台】 专属1-扬沙伤害-击飞 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8800\|2#0\|7#10000` |
| `500601013` | Damage | 【擂台】 专属1-抓击1伤害 (150%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#11200\|2#0\|7#10000` |
| `500601014` | Damage | 【擂台】 专属1-抓击2高击飞 (165%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#13600\|2#0\|7#10000` |
| `500601016` | Damage | 【擂台】 专属1-吼叫伤害 (12%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#18200\|2#0\|7#10000` |
| `500601023` | ChangeProperty | 【擂台】羊面悍狼-命中的敌人防御力降低，持续10秒 (20%) | 10 s | combineType Cover, combineNumber 1, calculateType Percentage, elementType ChangePropertyElement | `1#-2000\|2#0\|7#10000` |
| `500601025` | Damage | 【擂台】专属1-偷袭之爪-冲锋 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16000\|2#0\|7#10000` |
| `500601027` | Damage | 死亡回血 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `510200601` · JP 特性 · internal 利爪

Reduces this Kibo's DEF and increases this Kibo's ATK. Continuously restores this Kibo's Energy while off-field.

> Reduces own DEF by 10% and increases own ATK by 20%. While off-field, restores 25 Energy to self every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510755003` | ChangeProperty | 【擂台】羊面悍狼-攻击力提升 (攻击力上升30%) | -0.001 s | combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |
| `510755004` | ChangeProperty | 【擂台】羊面悍狼-防御力下降 (防御力下降10%。) | -0.001 s | combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#-1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
