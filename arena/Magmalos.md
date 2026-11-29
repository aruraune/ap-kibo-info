# Magmalos — Kibo Arena

JP マグマロス · id `500085` · element Fire Attribute, Earth · tier 4 · race Unique, Beast · role Support

[← Magmalos](../kibo/Magmalos.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Scorching Meteor — Arena Special Skill

id `50008510` · JP 灼熱の隕星 · internal 炽火陨星 · element Fire Attribute

Slams enemies and sets the area alight, dealing Fire DMG and Taunting enemies in range.

> Curls into a ball and charges enemies, dealing Fire DMG equal to 153% of ATK 3 times and Taunting enemies in the area for 6s. Sets the area ablaze for 5s, dealing Fire DMG equal to 50% of ATK to enemies every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500085047` | Control | 【擂台】专属2滚球陨星-嘲讽 (4s) | n/a | combineType Cover, elementType ControlElement | `1#6000\|2#0\|7#10000` |
| `500085048` | Damage | 【擂台】专属2滚球陨星-爆炸伤害 (100%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#45800\|2#0\|7#10000` |
| `500085051` | Damage | 【擂台】专属2滚球陨星-燃烧伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020085` · JP 特性 · internal 熔岩护甲

Increases DEF each time it takes DMG. Can stack.

> Each time it takes DMG, increases DEF by 12% (lasts 6s, max 3 stacks).

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510200852` | ChangeProperty | 【擂台】熔岩犰-坚韧-防御上升 (7%，最多3层) | 6 s | combineType Overlying, combineNumber 3, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#1200\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
