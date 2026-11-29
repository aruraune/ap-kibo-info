# Nightmit — Kibo Arena

JP ニートミット · id `500816` · element Dark, Earth · tier 4 · race Fantasy, Automaton · role Attack

[← Nightmit](../kibo/Nightmit.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Shadow Scythe — Arena Special Skill

id `50081605` · JP 暗影の鎌 · internal 暗影收割 · element Dark, Earth

Hits enemies repeatedly for Dark DMG. The final hit deals additional DMG based on the enemy's missing HP.

> Hits an enemy repeatedly for up to 165% of ATK as Dark DMG. Follows up with the scythe, dealing Dark DMG equal to 174% of ATK 1 time and Dark DMG equal to 33% of the enemy's missing HP 1 time.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500816007` | Damage | 【擂台】专属1-连段-1/4-基础伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5500\|2#0\|7#10000` |
| `500816010` | Damage | 【擂台】专属1-砸地伤害 (25%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8700\|2#0\|7#10000` |
| `500816011` | Damage | 【擂台】专属1-斩杀伤害 (MIN(300%,30%*敌方已损失生命)) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3300\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020816` · JP 特性 · internal 锐利镰刀

Increases this Kibo's ATK and CRIT Rate and reduces this Kibo's Max HP. Continuously restores this Kibo's Energy while off-field.

> Increases own ATK by 10% and CRIT Rate by 10%, and reduces own Max HP by 10%. While off-field, restores 25 Energy to self every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510208161` | ChangeProperty | 【擂台】暗夜守望者-暴击率提升 (20%。) | -0.001 s | combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |
| `510208162` | ChangeProperty | 【擂台】暗夜守望者-攻击力提升 (20%) | -0.001 s | combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |
| `510208163` | ChangeProperty | 【擂台】暗夜守望者-生命值下降10% | -0.001 s | combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement | `1#-1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
