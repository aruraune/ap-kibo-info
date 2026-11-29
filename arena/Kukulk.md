# Kukulk — Kibo Arena

JP クックルク · id `500306` · element Wind, Water Attribute · tier 6 · race Unique, Feather · role Attack

[← Kukulk](../kibo/Kukulk.md) · [arena index](README.md)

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

## Whirlwind Flurry — Arena Special Skill

id `50030605` · JP 旋風乱舞 · internal 与风共舞 · element Wind

Creates a storm field, dealing Wind DMG to enemies inside and inflicting "Armor Break". Can stack. When the field expires, removes "Armor Break" from enemies and deals Wind DMG based on the number of stacks removed. "Armor Break": Increases the target's DMG Taken.

> Creates a storm field, dealing up to 475% of ATK as Wind DMG and applying 1 stack of "Armor Break" to enemies inside (max 150 stacks, lasts 15s). When the field expires, removes all stacks of "Armor Break" from enemies inside and deals Wind DMG equal to 25% of ATK per 1 stack. "Armor Break": Increases the target's DMG Taken by 1%.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500306005` | Damage | 【正式】库库 专属1-玩风 持续伤害 (15.75%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#4000\|2#0\|7#10000` |
| `500306007` | Damage | 【正式】库库 专属1-玩风 拔矛 (36%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `7#10000\|8#500518022\|9#2500` |
| `500306008` | ChangeProperty | 降低敌方风抗性 (10%) | 10 s | combineType Cover, combineNumber 1, attributeID WIND_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-1000\|2#0\|7#10000` |
| `500306013` | Damage | 【正式】库库 专属1-玩风 爆发 (36%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#27500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020306` · JP 特性 · internal 柔软躯体

Reduces Max HP and increases Kibo Special Skill DMG. Continuously restores this Kibo's Energy while waiting to be deployed.

> Reduces own Max HP by 10% and increases Kibo Special Skill DMG by 10%. While off-field, restores 25 Energy to self every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510203061` | ChangeProperty | 生命值下降10% | -0.001 s | combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement | `1#-1000\|2#0\|7#10000` |
| `510203062` | ChangeProperty | 技能伤害提升 | -0.001 s | combineType Block, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
