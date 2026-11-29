# Ur — Kibo Arena

JP ウル · id `500072` · element Ice · tier 4 · race Unique, Beast · role Attack

[← Ur](../kibo/Ur.md) · [arena index](README.md)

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

## Frost Dash — Arena Special Skill

id `50007210` · JP フロストダッシュ · internal 极寒冲刺 · element Ice

Roars and charges forward, dealing Ice DMG to enemies and inflicting "Freeze". "Freeze": The target cannot act.

> Roars and charges forward, dealing Ice DMG equal to 514% of ATK to enemies and inflicting "Freeze" for 3s. "Freeze": The bearer cannot act.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500072012` | Damage | 【擂台】乌尔冲锋-吼叫伤害 (34.28%-冰属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#19000\|2#0\|7#10000` |
| `500072013` | Damage | 【擂台】乌尔冲锋-伤害 (34.28%-冰属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#32400\|2#0\|7#10000` |
| `500072014` | Control | 【擂台】乌尔-冰冻效果 (3s) | n/a | combineType Cover, combineNumber 1, elementType ControlElement | `1#3000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020072` · JP 特性 · internal 霜爪

Increases this Kibo's ATK. Continuously restores this Kibo's Energy while off-field.

> Increases own ATK by 10%. While off-field, restores 25 Energy to self every second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510200721` | ChangeProperty | 【擂台】乌尔-攻击力提升 (22%) | -0.001 s | combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
