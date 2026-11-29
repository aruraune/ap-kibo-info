# Popoty — Kibo Arena

JP ポポティ · id `500357` · element Wind, Wood Attribute · tier 4 · race Fantasy, Spirit · role Healing

[← Popoty](../kibo/Popoty.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Spore Spread — Arena Special Skill

id `50035705` · JP 胞子拡散 · internal 孢子扩散 · element Wind

Grants allied Kibo on the field effects that continuously restore HP and Energy. Both effects stack.

> Grants on-field allied Kibo continuous HP recovery. Restores 0.2% of their Max HP 1 time every second (lasts 12s, max 3 stacks). Also grants allied Kibo continuous Energy recovery. Restores 4 Energy 1 time every second (lasts 12s, max 3 stacks).

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500357005` | Damage | 【擂台】风绒守护增益  恢复 | n/a | combineType Coexist, combineNumber 99999, elementType DamageElement | `1#20\|2#0\|7#10000` |
| `500357008` | Sp | 【擂台】风绒守护增益-回能 | n/a | combineType Coexist, combineNumber 999999, elementType SpElement | `1#4\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020358` · JP 特性 · internal 播种

Increases the ATK of allied Kibo on the field.

> Increases ATK of allied Kibo on the field by 12%.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510203582` | ChangeProperty | 绒绒云-被动加攻 (攻击力上升20%) | -0.001 s | combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1200\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
