# Bromol — Kibo Arena

JP ブローモル · id `500137` · element Earth · tier 4 · race Unique, Beast · role One Hit

[← Bromol](../kibo/Bromol.md) · [arena index](README.md)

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

## Armored Charge — Arena Special Skill

id `50013708` · JP 装甲の突撃 · internal 护甲冲锋 · element Earth

Lets out a short roar, shielding nearby allied Kibo and Taunting nearby enemies. Then charges the target, stopping on hit and dealing Earth DMG to enemies in the area.

> Lets out a short bark, giving nearby allied Kibo a shield equal to 5% of this Kibo's Max HP for 10s. Also Taunts nearby enemies for 6s. Then charges at the target, stopping on contact and dealing Earth DMG equal to 215% of ATK to enemies in range.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500137019` | Shield | 【擂台】护盾 (5%生命上限护盾) | n/a | combineType Coexist, combineNumber -1, elementType ShieldElement | `1#500\|2#0\|7#10000` |
| `500137023` | Damage | 【擂台】1段撞伤害 (伤害) | n/a | maxCount 9999, combineType Coexist, combineNumber -1, elementType DamageElement | `1#8600\|2#0\|7#10000` |
| `500137024` | Damage | 【擂台】1段顶伤害 (伤害) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12900\|2#0\|7#10000` |
| `500137025` | Damage | 【擂台】1段顶伤害-多段hit1 (伤害) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#4333\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020137` · JP 特性 · internal 威慑

After using a Kibo Special Skill, reduces this Kibo's DMG Taken.

> After using a Kibo Special Skill, reduces own DMG Taken by 40% for 5s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510201372` | Sp | 【擂台】磐甲兽-蓄愤-受击回能 | n/a | combineType Cover, elementType SpElement | `1#10\|2#0\|7#10000` |
| `510201374` | ChangeProperty | 【擂台】磐甲兽-威慑-减伤 | 5 s | combineType Cover, frequency 1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement | `1#4000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
