# Blue Signa — Kibo Arena

JP ブルーシィグナ · id `500187` · element Water Attribute · tier 5 · race Unique, Feather · role One Hit

[← Blue Signa](../kibo/Blue_Signa.md) · [arena index](README.md)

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

## Wing Dance Spin — Arena Special Skill

id `50018705` · JP 羽舞の旋撃 · internal 羽舞旋击 · element Water Attribute

Attacks repeatedly while moving forward, dealing Water DMG to enemies in its path.

> Steps forward and attacks repeatedly, dealing up to 865% of ATK as Water DMG to enemies.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500187006` | Damage | 【擂台】专属2 布鲁达冲锋 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#13000\|2#0\|7#10000` |
| `500187007` | Damage | 【擂台】专属2 蓝羽冲撞 收尾 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16500\|2#0\|7#10000` |
| `500187008` | Damage | 【擂台】专属2 蓝羽冲撞 收尾2 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#18000\|2#0\|7#10000` |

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
