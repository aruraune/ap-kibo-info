# Inkchalk Haunt — Kibo Arena

JP 黒白無安 · id `500558` · element Dark · tier 4 · race Fantasy, Spirit · role Support

[← Inkchalk Haunt](../kibo/Inkchalk_Haunt.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Soul-Draining Barrier — Arena Special Skill

id `50055804` · JP 吸魂結界 · internal 摄灵领域 · element Dark

Deals Dark DMG to nearby enemies multiple times and restores HP to allied Kibo.

> Creates a field, dealing Dark DMG equal to 55% of ATK to enemies inside up to 5 times. Also heals allied Kibo 5 times, restoring HP equal to 30% of this Kibo's ATK per 1 heal.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500558009` | Damage | 【擂台】黑白无安伤害 | n/a | maxCount -1, combineType Cover, elementType DamageElement | `1#5500\|2#0\|7#10000` |
| `500558012` | Damage | 【擂台】黑白无安-专属技能最后一段伤害 | n/a | maxCount -1, combineType Cover, elementType DamageElement | `1#2800\|2#0\|7#10000` |
| `500558018` | Damage | 【擂台】黑白无安-默认治疗-特效版 (25%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `510200750` · JP 特性 · internal 恶灵转换

While on-field, grants a shield when an allied Kibo at full HP receives healing. While off-field, continuously restores this Kibo's Energy.

> While on-field, when an allied Kibo at full HP receives healing, grants a shield equal to 7% of that Kibo's Max HP. The shield lasts 10s. Can trigger up to 1 time every 5s. While off-field, restores 25 own Energy per second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510468027` | Shield | 【擂台】大白大黑-治疗溢出护盾 (3%护盾) | n/a | combineType Cover, combineNumber -1, elementType ShieldElement | `1#700\|2#10000\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
