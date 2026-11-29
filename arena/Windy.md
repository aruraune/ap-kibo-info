# Windy — Kibo Arena

JP ウィンディ · id `500126` · element Wind · tier 1 · race Fantasy, Elemental · role Support

[← Windy](../kibo/Windy.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Wind Blade — Skill

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Wind Sprite's Gale — Arena Special Skill

id `50012605` · JP 風精の烈風 · internal 烈风 · element Wind

Conjures a tornado at the enemy's location, pulling in nearby enemies and dealing Wind DMG.

> Creates a gale around the enemy, pulling in nearby enemies and dealing Wind DMG equal to 76% of ATK 7 times.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500126012` | Damage | 【擂台】纱岚灵偶-专属2-烈风螺旋 (17%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#7600\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020128` · JP 特性 · internal 风蚀

When this Kibo's Special Skill hits an enemy, restores Energy to allied Kibo on the field. While off-field, continuously restores this Kibo's Energy.

> When own Special Skill hits an enemy, restores 10 Energy to allied Kibo on the field. While off-field, restores 25 Energy to self every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510201281` | ChangeProperty | 【擂台】风灵偶-风蚀-降风抗 | 10 s | combineType Overlying, combineNumber 5, attributeID WIND_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-600\|2#0\|7#10000` |
| `510201284` | Sp | 【擂台】风灵偶-回能 | n/a | combineType Cover, elementType SpElement | `1#10\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
