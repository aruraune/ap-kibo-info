# Snowmy — Kibo Arena

JP スノウミー · id `500080` · element Ice · tier 6 · race Fantasy, Spirit · role One Hit

[← Snowmy](../kibo/Snowmy.md) · [arena index](README.md)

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

## Curse of Snow — Arena Special Skill

id `50008005` · JP 雪の呪い · internal 雪咒 · element Ice

Rains 4 ice spears on the target in succession, dealing Ice DMG.

> Rains 4 Ice Spears onto the target in succession, dealing Ice DMG equal to 78% of ATK per 1 spear.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500080007` | Damage | 【擂台】专属2-伤害 (高击飞) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#7800\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020081` · JP 特性 · internal 碎冰

When dealing DMG to an enemy affected by "Freeze", deals additional Ice DMG and grants self "Icebreaker". Can stack. "Freeze": The target cannot act. "Icebreaker": Increases Ice DMG dealt and DEF Penetration.

> When dealing DMG to an enemy affected by "Freeze", deals additional Ice DMG equal to 2% of the target's Max HP and grants self "Icebreaker" (max 99 stacks). "Freeze": The target cannot act. "Icebreaker": Increases Ice DMG dealt by 2% and DEF Penetration by 2%.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510200813` | ChangeProperty | 【擂台】自身冰元素伤害提升2% | -0.001 s | maxCount -1, combineType Overlying, combineNumber 99, attributeID ICE_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#200\|2#0\|7#10000` |
| `510200814` | ChangeProperty | 【擂台】物理伤穿透提升1% | -0.001 s | maxCount -1, combineType Overlying, combineNumber 99, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement | `1#200\|2#0\|7#10000` |
| `510200815` | Damage | 【擂台】碎冰兔-特性-命中冰冻敌人额外伤害 (2%最大生命值) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#200\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
