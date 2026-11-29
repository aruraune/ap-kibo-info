# Bluda — Kibo Arena

JP ブルーダ · id `500186` · element Water Attribute · tier 5 · race Unique, Feather · role One Hit

[← Bluda](../kibo/Bluda.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Water Bomb — Skill

id `5020013` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Raging Wave Spin — Arena Special Skill

id `50018605` · JP 激浪の旋撃 · internal 激浪旋冲 · element Water Attribute

Rams enemies, dealing Water DMG.

> Builds up power and performs a spiraling charge, dealing up to 562% of ATK as Water DMG.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500186005` | Damage | 【擂台】专属2 布鲁达冲锋 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#23000\|2#0\|7#10000` |
| `500186006` | Damage | 【擂台】专属2 布鲁达冲锋 收尾 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#33200\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020187` · JP 特性 · internal 水羽

Increases this Kibo's Water DMG and reduces Fire DMG taken.

> Increases own Water DMG by 20% and reduces Fire DMG taken by 10%.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510201871` | ChangeProperty | 蓝羽西格尼-加水伤 (水属性伤害提高) | -0.001 s | combineType Cover, attributeID WATER_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |
| `510201872` | ChangeProperty | 蓝羽西格尼-加火抗 (火属性抗性提高) | -0.001 s | combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
