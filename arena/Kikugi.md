# Kikugi — Kibo Arena

JP キクギ · id `500754` · element Earth · tier 3 · race Unique, Beast · role Healing

[← Kikugi](../kibo/Kikugi.md) · [arena index](README.md)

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

## Kikugi's Ward — Arena Special Skill

id `50075410` · JP キクギの守護 · internal 【擂台】木钉专属 · element Earth

Grants a shield to allied Kibo in range. If no other allied Kibo are in range, grants an additional shield to this Kibo.

> Shields allied Kibo in the area for 10% of this Kibo's Max HP for 10s. If there are no other allied Kibo in the area, grants self an additional shield equal to 16% of Max HP for 10s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500754003` | Shield | 【擂台】木钉-护盾 (10%最大生命值) | n/a | combineType Coexist, combineNumber -1, elementType ShieldElement | `1#1000\|2#10000\|7#10000` |
| `500754006` | Shield | 【擂台】木钉-二段护盾 (5%最大生命值) | n/a | combineType Coexist, combineNumber -1, elementType ShieldElement | `1#1600\|2#10000\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020134` · JP 特性 · internal 再生护甲

Increases the effectiveness of shields this Kibo receives.

> Increases the strength of shields granted to self by 40%.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510201341` | ChangeProperty | 加杜-被动 (施加护盾增幅60%) | -0.001 s | combineType Cover, attributeID SUFFER_SHIELDUP, calculateType Extra, elementType ChangePropertyElement | `1#4000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
