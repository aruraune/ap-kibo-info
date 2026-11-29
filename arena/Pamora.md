# Pamora — Kibo Arena

JP パモーラ · id `500296` · element Lightning, Wind · tier 4 · race Unique, Feather · role One Hit

[← Pamora](../kibo/Pamora.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Thunder Dash — Arena Special Skill

id `50029620` · JP 雷霆の疾走 · internal 雷霆穿梭 · element Lightning

Increases this Kibo's CRIT Rate and rushes forward, dealing Lightning DMG to enemies and inflicting "Shock". "Shock": Taking a Lightning critical hit triggers 1 lightning bolt that deals Lightning DMG to the target.

> Increases own CRIT Rate by 20% and rushes forward across the battlefield, dealing Lightning DMG equal to 567% of ATK to enemies and inflicting "Shock" for 6s. "Shock": When the bearer takes Lightning CRIT DMG, calls down 1 lightning bolt that deals Lightning DMG equal to 3% of the bearer's Max HP.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500296104` | Damage | 【擂台】冲锋伤害 (160%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#56700\|2#0\|7#10000` |
| `500296106` | ChangeProperty | 【擂台】帕莫拉-专属-暴击率提升 (暴击率提升10%) | -0.001 s | combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020296` · JP 特性 · internal 雷羽

Dealing DMG to an enemy increases the Lightning DMG that enemy takes. Continuously restores this Kibo's Energy while off-field.

> Dealing DMG to an enemy increases the Lightning DMG it takes by 15% for 12s. While off-field, restores 25 Energy to self every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510202962` | ChangeProperty | 【擂台】帕莫拉-雷属性抗性降低 (15%) | 12 s | combineType Cover, combineNumber 1, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-1500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
