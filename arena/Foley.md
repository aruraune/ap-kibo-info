# Foley — Kibo Arena

JP フォーリー · id `500518` · element Wood Attribute · tier 5 · race Fantasy, Spirit · role Attack

[← Foley](../kibo/Foley.md) · [arena index](README.md)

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

## Thorn Field — slot 3

id `50051808` · JP 荊棘の領域 · internal 荆棘领域 · element Wood Attribute

For a short time, attacks continuously fire seeds at enemies, dealing Wood DMG on hit.

> For 12s, attacks fire 3 seeds at enemies in succession, dealing {0} of ATK as Wood DMG per 1 seed to enemies hit.

| Lv | {0} |
|---|---|
| 1 | 131% |

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500518013` | Damage | 【正式】散射荆棘-子弹伤害 (77%-木属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#4300\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Thorn Field — Arena Special Skill

id `50051805` · JP 荊棘の領域 · internal 荆棘领域 · element Wood Attribute

For a short time, attacks continuously fire seeds at enemies. On hit, deals Wood DMG and inflicts "Armor Break". Stacks. "Armor Break": The target takes more DMG.

> For 12s, changes its attack to firing 3 seeds at enemies in succession. Each 1 seed deals Wood DMG equal to 43% of ATK on hit. Also inflicts 2 stacks of "Armor Break" (max 150 stacks, lasts 15s). "Armor Break": The target takes 1% more DMG.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500518013` | Damage | 【正式】散射荆棘-子弹伤害 (77%-木属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#4300\|2#0\|7#10000` |
| `500518022` | ChangeProperty | 通用-可叠加的易伤 | 15 s | maxCount -1, combineType Overlying, combineNumber 150, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement | `1#-100\|2#0\|7#10000\|8#500518022\|9#-100` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020518` · JP 特性 · internal 森浮浮特性

Increases this Kibo's ATK based on its distance to the nearest enemy.

> Increases own ATK based on distance to the nearest enemy. The farther away the enemy, the greater the increase, up to 30%.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510205181` | ChangeProperty | 远离敌人加攻-1 (攻击力上升10%) | -0.001 s | combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |
| `510205182` | ChangeProperty | 远离敌人加攻-2 (攻击力上升10%) | -0.001 s | combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |
| `510205183` | ChangeProperty | 远离敌人加攻-3 (攻击力上升10%) | -0.001 s | combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
