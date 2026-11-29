# Autamit — Kibo Arena

JP オータミット · id `500470` · element Earth · tier 4 · race Fantasy, Automaton · role Attack

[← Autamit](../kibo/Autamit.md) · [arena index](README.md)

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

## Scythe Storm — Arena Special Skill

id `50047009` · JP サイスストーム · internal 镰舞风暴 · element Earth

Spins and slashes, dealing Earth DMG to nearby enemies.

> Performs a series of spinning attacks, dealing up to 321% of ATK as Earth DMG. Then leaps and swings its scythe down, dealing up to 313% of ATK as Earth DMG.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500470037` | Damage | 【擂台】挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#7700\|2#0\|7#10000` |
| `500470038` | Damage | 【擂台】挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#9000\|2#0\|7#10000` |
| `500470039` | Damage | 【擂台】挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#17300\|2#0\|7#10000` |
| `500470040` | Damage | 【擂台】挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#14000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020470` · JP 特性 · internal 锋利镰刀

Reduces this Kibo's Max HP and increases this Kibo's ATK and CRIT Rate.

> Reduces own Max HP by 10% and increases own ATK by 10% and CRIT Rate by 10%.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510204701` | ChangeProperty | 秋日守望者-生命值下降% | -0.001 s | combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement | `1#-1000\|2#0\|7#10000` |
| `510204702` | ChangeProperty | 秋日守望者-攻击力提升% | -0.001 s | combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |
| `510204703` | ChangeProperty | 秋日守望者-暴击率提升% | -0.001 s | combineType Block, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
