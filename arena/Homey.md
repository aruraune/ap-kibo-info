# Homey — Kibo Arena

JP ホーミィ · id `500129` · element Lightning · tier 4 · race Unique, Beast · role Attack

[← Homey](../kibo/Homey.md) · [arena index](README.md)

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

## Young Monkey's Claw Sharpening — Arena Special Skill

id `50012904` · JP 子猿の爪とぎ · internal 稚猴抓 · element Lightning

Attacks enemies, dealing Lightning DMG.

> Attacks enemies, dealing Lightning DMG equal to 207% of ATK.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500129009` | Damage | 【擂台】专属—呼姆猴爪击（强）（右） (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#20700\|2#0\|7#10000` |
| `500129010` | Damage | 【擂台】专属—呼姆猴爪击（弱）（右） (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#22400\|2#0\|7#10000` |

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
