# Heavylo — Kibo Arena

JP ヘヴィーロ · id `500468` · element Earth · tier 4 · race Unique, Beast · role One Hit

[← Heavylo](../kibo/Heavylo.md) · [arena index](README.md)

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

## Heavy Ground-Shaking Strike — Arena Special Skill

id `50046806` · JP 地揺れの重撃 · internal 震袭连踏 · element Earth

Fires a shockwave at enemies, repeatedly dealing Earth DMG and increasing this Kibo's DEF. Can stack.

> Stomps the ground and sends 1 homing shockwave at the target, dealing up to 504% of ATK as Earth DMG. The shockwave can explode up to 3 times. Each 1 enemy hit by a blast increases own DEF by 6% (lasts 20s, max 5 stacks).

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500468006` | Damage | 【擂台】重岩踩踏-伤害 (189%-地属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16800\|2#0\|7#10000` |
| `500468009` | ChangeProperty | 【擂台】重岩蹄-防御力提升6%，可叠加5次 (6%提升，5次，20s) | 20 s | combineType Overlying, combineNumber 5, frequency 99999, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#600\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `510200468` · JP 特性 · internal 大地能量

When taking DMG, restores Energy to allied Kibo on the field.

> When taking DMG, restores 65 Energy to on-field allied Kibo. Can trigger up to 1 time every 5s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510468023` | Sp | 【擂台】重岩蹄-受伤回能 (立即加50点能量) | n/a | combineType Cover, elementType SpElement | `1#65\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
