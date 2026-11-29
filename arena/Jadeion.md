# Jadeion — Kibo Arena

JP ジェイディオン · id `500871` · element Ice · tier 8 · race Unique, Scale · role Support

[← Jadeion](../kibo/Jadeion.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Ice Pillar — Skill

id `5030012` · JP 氷柱 · internal 冰锥 · element Ice

Fires 3 Ice Pillars at enemies, dealing Ice DMG on hit.

> Fires 3 Ice Pillars at enemies, dealing Ice DMG equal to 20% of ATK per 1 pillar to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Ice Spear — Skill

id `5030013` · JP 氷の槍 · internal 冰矛 · element Ice

Fires an Ice Spear at enemies, dealing Ice DMG on hit.

> Fires 1 ice spear at enemies, dealing Ice DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Frost Blossom Flurry — Arena Special Skill

id `50087110` · JP 氷華乱舞 · internal 冰菱矩阵 · element Ice

Fires multiple clusters of ice, dealing Ice DMG to enemies, increasing their Ice DMG Taken, and inflicting "Chill". "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

> Fires multiple clusters of ice, dealing up to 634% of ATK as Ice DMG and increasing enemy Ice DMG Taken by 20% for 16s. Also inflicts up to 10 stacks of "Chill". "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500871006` | Damage | 【擂台】冰菱矩阵-高伤害 (X%-冰属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12200\|2#0\|7#10000` |
| `500871007` | ChangeProperty | 【擂台】冰菱矩阵-冰元素抗性下降 (冰元素抗性下降【5%+超限强度/100*2%】，持续16秒) | 16 s | combineType Cover, combineNumber 1, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-2000\|2#0\|7#10000` |
| `500871008` | Damage | 【擂台】冰菱矩阵-低伤害 (15%-冰属性) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020871` · JP 特性 · internal 玉鳞玄龙-冰天气

On entering the field, changes the weather to "Frost and Snow". "Frost and Snow": Increases Ice DMG dealt by all on-field Ice Kibo and continuously applies "Chill" to on-field Kibo of other elements. "Chill": Becomes "Freeze" at 10 stacks. "Freeze": The target cannot act.

> On entry, resonates with a Star Vessel to change the weather to "Frost and Snow" for 30s. "Frost and Snow": All Ice Kibo on the field deal 30% more Ice DMG. All other Kibo on the field gain 1 stack of "Chill" every second. "Chill": At 10 stacks, becomes "Freeze". "Freeze": The bearer cannot act.
