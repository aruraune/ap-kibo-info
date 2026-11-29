# Garlicfluff — Kibo Arena

JP 蒜絨 · id `500896` · element Wood Attribute · tier 3 · race Unique, Feather · role One Hit

[← Garlicfluff](../kibo/Garlicfluff.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Garlic in Full Bloom — Arena Special Skill

id `50089610` · JP 大蒜の香り満開 · internal 【擂台】蒜绒-宠物大招 · element Wood Attribute

Charges in the air, then rushes forward, dealing Wood DMG to enemies hit. On hit, leaves acrid smoke that increases the Wood DMG taken by enemies who touch it.

> Charges up in midair, then rushes forward, dealing Wood DMG equal to 294% of ATK to enemies hit. On hit, leaves acrid smoke that increases Wood DMG Taken by 20% for enemies that touch it.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500896005` | Damage | 【擂台】蒜绒-大招 (17%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#29400\|2#0` |
| `500896006` | ChangeProperty | 【擂台】蒜绒-刺激性气体-木属性易伤 | 1 s | combineType Cover, combineNumber 1, attributeID WOOD_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020897` · JP 特性 · internal 蒜绒-部署支援

While on-field, periodically restores Deployment Cost.

> While on-field, restores 1 Deployment Cost every 15s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510208972` | ChangeProperty | 【擂台】蒜球-生命值上升20% | -0.001 s | combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
