# Firock — Kibo Arena

JP フィーロック · id `500212` · element Fire Attribute · tier 5 · race Fantasy, Elemental · role Support

[← Firock](../kibo/Firock.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Explosive Rock Ward — Arena Special Skill

id `50021205` · JP 爆岩の守護 · internal 爆岩护盾 · element Fire Attribute

Slams the ground, dealing Fire DMG to enemies and creating a shield that counterattacks.

> Slams the ground, dealing Fire DMG equal to 563% of ATK to nearby enemies and deploying 1 shield that absorbs damage for 5s. When an enemy touches it, the shield explodes in retaliation, dealing Fire DMG equal to 805% of this Kibo's ATK to enemies in range.

**Cooldown in the Kibo Arena:** 11.6 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500212005` | Damage | 【擂台】专属1-火岩护盾砸地伤害 (280%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#56300\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020212` · JP 特性 · internal 援护

When using a Special Skill, increases DEF of allied Kibo on the field. While off-field, continuously restores this Kibo's Energy.

> When using a Special Skill, increases DEF of allied Kibo on the field by 20% for 5s. While waiting to deploy, restores 25 own Energy per second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510202121` | ChangeProperty | 【擂台】火岩卫-防御力上升 (30%) | 5 s | combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
