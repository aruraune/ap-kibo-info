# Melppo — Kibo Arena

JP メルッポ · id `500157` · element Fire Attribute · tier 3 · race Unique, Feather · role Attack

[← Melppo](../kibo/Melppo.md) · [arena index](README.md)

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

## Blazing Whirlwind — Arena Special Skill

id `50015705` · JP 烈火の旋風 · internal 焰火旋风 · element Fire Attribute

Attacks enemies for Fire DMG.

> Creates a Fire Tornado and advances with it, dealing up to 555% of ATK as Fire DMG to enemies.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500157009` | Damage | 【擂台】焰火雀-专属2-焰火旋风突进伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#24500\|2#0\|7#10000` |
| `500157010` | Damage | 【擂台】焰火雀-专属2-火龙卷风伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#31000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020158` · JP 特性 · internal 燃喙

Increases this Kibo's ATK. Continuously restores this Kibo's Energy while off-field. At the start of battle, gains additional continuous Energy recovery.

> Increases own ATK by 20%. While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510201581` | ChangeProperty | 【擂台】火烈鹰-加攻 (上场10秒内，攻击力上升27%。) | -0.001 s | combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
