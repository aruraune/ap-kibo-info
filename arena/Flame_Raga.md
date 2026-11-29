# Flame Raga — Kibo Arena

JP フレイムラーガ · id `500814` · element Fire Attribute, Earth · tier 5 · race Unique, Beast · role One Hit

[← Flame Raga](../kibo/Flame_Raga.md) · [arena index](README.md)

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

## Roiling Blaze — Arena Special Skill

id `50081404` · JP 烈焔滾々 · internal 烈焰滚滚 · element Fire Attribute, Earth

Rolls into enemies, dealing Fire DMG and inflicting "Burn". "Burn": Deals Fire DMG to the target every 1s.

> Rolls into enemies and doubles back, dealing up to 360% of ATK as Fire DMG. Finishes by leaping up and slamming down, dealing Fire DMG equal to 336% of ATK to enemies in range and inflicting "Burn" for 16s. "Burn": Deals Fire DMG equal to 4% of the source's ATK every second.

**Cooldown in the Kibo Arena:** 7 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500814008` | Damage | 【擂台】冲撞伤害 (15%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#36000\|2#0\|7#10000` |
| `500814009` | Damage | 【擂台】跳砸伤害 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#33600\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `5102814` · JP 特性 · internal 火焰表皮

Deals more DMG to enemies afflicted with "Burn". "Burn": Deals Fire DMG every 1s.

> Deals 50% more DMG to enemies afflicted with "Burn". "Burn": Deals Fire DMG equal to 4% of the inflicter's ATK every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510281401` | ChangeProperty | 对处于灼烧状态下的敌人造成伤害提升50%； | -0.001 s | maxCount -1, combineType Cover, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#5000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
