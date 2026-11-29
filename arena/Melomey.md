# Melomey — Kibo Arena

JP メロウミー · id `500093` · element Light · tier 3 · race Common · role Healing

[← Melomey](../kibo/Melomey.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Emergency Heal — Arena Special Skill

id `500093004` · JP 緊急回復 · internal 紧急治疗 · element Light

Restores HP to allied Kibo on the field.

> Heals on-field allied Kibo for 165% of this Kibo's ATK.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500093028` | Damage | 默认治疗 (234%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020093` · JP 特性 · internal 温暖皮毛

Reduces this Kibo's Max HP and increases this Kibo's Healing Bonus. Continuously restores this Kibo's Energy while off-field.

> Reduces own Max HP by 10% and increases Healing Bonus by 30%. While off-field, restores 25 own Energy per second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `51020055` | ChangeProperty | 目绒兔-被动 (治疗效果上升42%) | -0.001 s | combineType Cover, attributeID SHOOT_HEALUP, calculateType Extra, elementType ChangePropertyElement | `1#3000\|2#0\|7#10000` |
| `510200551` | ChangeProperty | 目绒兔-被动 (生命值下降10%) | -0.001 s | combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement | `1#-1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
