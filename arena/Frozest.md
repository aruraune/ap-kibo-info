# Frozest — Kibo Arena

JP フローゼスト · id `500116` · element Ice · tier 1 · race Fantasy, Elemental · role Attack

[← Frozest](../kibo/Frozest.md) · [arena index](README.md)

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

## Frost Spirit's Domain — Arena Special Skill

id `50011605` · JP 霜霊の寒域 · internal 霜灵寒域 · element Ice

Creates a field of frost, dealing Ice DMG to enemies and inflicting "Freeze". "Freeze": The target cannot act.

> Creates a field of frost, dealing Ice DMG equal to 298% of ATK and inflicting "Freeze" on enemies for 3s. "Freeze": The target cannot act.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500116048` | Damage | 【擂台】霜灵偶-专属技能伤害 (300%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#29800\|2#0\|7#10000` |
| `500116049` | ChangeProperty | 【擂台】冰元素抗性下降 (40%，10秒) | 10 s | combineType Cover, attributeID ICE_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |
| `500116050` | Control | 【擂台】霜灵偶-冰冻效果3秒 | n/a | combineType Cover, combineNumber 1, elementType ControlElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020116` · JP 特性 · internal 冰冻身躯

While on-field, increases the Energy Recovery Efficiency of allied Ice Kibo on the field. When near death, restores Energy to allied Ice Kibo. Continuously restores this Kibo's Energy while off-field.

> While on-field, increases Energy Recovery Efficiency of allied Ice Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Ice Kibo. While off-field, restores 25 own Energy per second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510201164` | ChangeProperty | 【擂台】霜灵偶-能量充盈-加回能效果 (回能效率提升20%) | 2 s | combineType Overlying, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |
| `510201166` | Sp | 【擂台】霜灵偶-能量充盈-死亡回能 (立即加232点能量) | n/a | combineType Cover, elementType SpElement | `1#300\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
