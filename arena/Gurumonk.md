# Gurumonk — Kibo Arena

JP グルマンク · id `500131` · element Lightning · tier 4 · race Unique, Beast · role Attack

[← Gurumonk](../kibo/Gurumonk.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Lightning Shot — Skill

id `5070012` · JP 雷弾 · internal 雷弹 · element Lightning

Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Great Ape's Scratch — Arena Special Skill

id `50013106` · JP 大猿のひっかき · internal 环影连击 · element Lightning

Attacks enemies repeatedly, dealing Lightning DMG.

> Claws enemies repeatedly, dealing up to 543% of ATK as Lightning DMG.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500131011` | Damage | 【擂台】专属—环尾猴爪击（弱）（左） (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12700\|2#0\|7#10000` |
| `500131012` | Damage | 【擂台】专属—环尾猴爪击（弱）（右） (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12900\|2#0\|7#10000` |
| `500131013` | Damage | 【擂台】专属—环尾猴爪击（强） (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#14000\|2#0\|7#10000` |
| `500131014` | Damage | 【擂台】专属—环尾猴爪击（强） (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#14700\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `5102131` · JP 特性 · internal 钢爪

Each time it deals DMG to an enemy, increases the Lightning DMG that enemy takes. Stacks.

> Each time it deals DMG, increases enemy Lightning DMG Taken by 2% (lasts 10s, max 10 stacks).

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510213102` | ChangeProperty | 雷元素抗性下降1% | 10 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-200\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
