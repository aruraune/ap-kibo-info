# Owlnighter — Kibo Arena

JP ニィトール · id `500355` · element Dark · tier 4 · race Unique, Feather · role One Hit

[← Owlnighter](../kibo/Owlnighter.md) · [arena index](README.md)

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

## Shadow Knockdown — Arena Special Skill

id `50035505` · JP 暗影の叩き落とし · internal 暗影下压 · element Dark

Repeatedly pounces on enemies and slams them, dealing Dark DMG.

> Leaps at enemies and slams them 3 times, dealing Dark DMG equal to 247% of ATK per 1 slam.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500355004` | Damage | 【擂台】夜猫鸮 暗影下压 伤害 (257%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#24700\|2#0\|7#10000` |
| `500355006` | Damage | 【擂台】夜猫鸮 暗影下压 结尾追加 (257%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1800\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `510200355` · JP 特性 · internal 暗影威压

While on-field, increases CRIT Rate of allied Kibo on the field. While off-field, continuously restores this Kibo's Energy.

> While on-field, increases the CRIT Rate of allied Kibo on the field by 20%. While off-field, restores 25 Energy to self every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510355001` | ChangeProperty | 【擂台】夜幕-所有奇波暴击率上升20% | 1 s | combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
