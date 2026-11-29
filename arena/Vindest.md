# Vindest — Kibo Arena

JP バインデスト · id `500149` · element Wood Attribute · tier 1 · race Fantasy, Elemental · role Attack

[← Vindest](../kibo/Vindest.md) · [arena index](README.md)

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

## Overgrowing Vines — Arena Special Skill

id `50014905` · JP 繁茂する蔓 · internal 繁生枝蔓 · element Wood Attribute

Attacks enemies, dealing Wood DMG and inflicting "Bind". "Bind": The target cannot move.

> Summons branches that strike ahead, dealing Wood DMG equal to 342% of ATK to enemies and inflicting "Bind" for 5s. "Bind": The bearer cannot move.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500149005` | Damage | 【擂台】丛枝繁出-伤害 持续 (5%-木属性-魔法) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#34200\|2#0\|7#10000` |
| `500149006` | Control | 【擂台】束缚 控制效果 | n/a | combineType Cover, elementType ControlElement | `1#5000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020149` · JP 特性 · internal 能量充盈

While on-field, increases the Energy Recovery Efficiency of allied Wood Kibo on the field. When near death, restores Energy to allied Wood Kibo. Continuously restores this Kibo's Energy while off-field.

> While on-field, increases Energy Recovery Efficiency of allied Wood Kibo on the field by 20%. When near defeat, restores 300 Energy to allied Wood Kibo. While off-field, restores 25 own Energy per second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510201493` | ChangeProperty | 【擂台】蔓灵偶-能量充盈-加回能效果 (木属性奇波回能效率提升20%) | 2 s | combineType Overlying, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |
| `510201494` | Sp | 【擂台】蔓灵偶-能量充盈-死亡回能 (立即加300点能量) | n/a | combineType Cover, elementType SpElement | `1#300\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
