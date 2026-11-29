# Cheshabat — Kibo Arena

JP チェシャバット · id `500181` · element Dark · tier 4 · race Fantasy, Spirit · role Support

[← Cheshabat](../kibo/Cheshabat.md) · [arena index](README.md)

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

## Tremor Sound Wave — Arena Special Skill

id `50018105` · JP 激震の音波 · internal 汹涌音波 · element Dark

Releases a sound wave that deals Dark DMG to enemies and increases the Dark DMG they take.

> Releases a sound wave, dealing up to 428% of ATK as Dark DMG to enemies ahead and increasing the Dark DMG they take by 20% for 16s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `540067` | ChangeProperty | 暗元素抗性下降2 (暗元素抗性下降【9.00%】，持续16秒) | 16 s | combineType Cover, attributeID DARK_DEFENSE, calculateType Extra, exitBattleClear True, elementType ChangePropertyElement | `1#-2000\|2#0\|7#10000` |
| `500181007` | Damage | 【正式】专属1汹涌音波 收尾第一击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#7400\|2#0\|7#10000` |
| `500181009` | Damage | 【正式】专属1汹涌音波 收尾 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#10200\|2#0\|7#10000` |
| `500181011` | Damage | 【正式】专属1汹涌音波 持续攻击L | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#6300\|2#0\|7#10000` |
| `500181012` | Damage | 【正式】专属1汹涌音波 持续攻击R | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2427\|2#0\|7#10000` |
| `510181001` | ChangeProperty | 【擂台】笑面蝠-能量充盈-加回能效果 (回能效率提升43%) | 1.5 s | combineType Cover, combineNumber 1, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020181` · JP 特性 · internal 蝠翼

While on-field, increases Energy Recovery Efficiency of allied Dark Kibo. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> While on-field, increases Energy Recovery Efficiency of allied Dark Kibo by 20%. While off-field, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.
