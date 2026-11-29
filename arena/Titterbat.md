# Titterbat — Kibo Arena

JP ニャバット · id `500180` · element Dark · tier 4 · race Fantasy, Spirit · role Support

[← Titterbat](../kibo/Titterbat.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Deafening Sound Wave — Arena Special Skill

id `50018005` · JP 喧騒の音波 · internal 喧哗音波 · element Dark

Releases a sound wave that deals Dark DMG to enemies and increases the Dark DMG they take.

> Releases a sound wave, dealing up to 200% of ATK as Dark DMG to enemies ahead and increasing the Dark DMG they take by 20% for 16s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500180005` | Damage | 【正式】专属1喧哗音波 持续攻击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#6300\|2#0\|7#10000` |
| `500180006` | Damage | 【正式】专属1喧哗音波 收尾 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#7400\|2#0\|7#10000` |
| `500180008` | ChangeProperty | 【擂台】嘻哈蝠-暗元素抗性下降1  (暗元素抗性下降【0.91%】，持续16秒) | 16 s | combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020181` · JP 特性 · internal 蝠翼

While on-field, increases Energy Recovery Efficiency of allied Dark Kibo. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> While on-field, increases Energy Recovery Efficiency of allied Dark Kibo by 20%. While off-field, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.
