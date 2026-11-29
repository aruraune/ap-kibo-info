# Rafau — Kibo Arena

JP ラファウ · id `500167` · element Lightning · tier 5 · race Unique, Beast · role Support

[← Rafau](../kibo/Rafau.md) · [arena index](README.md)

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

## Call Lightning — Arena Special Skill

id `50016704` · JP 雷呼び · internal 引雷 · element Lightning

Calls down lightning on the target, dealing Lightning DMG.

> Channels lightning and fires 1 fast lightning projectile at the target. It explodes on hit, dealing up to 537% of ATK as Lightning DMG to enemies in the area.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500167003` | ChangeProperty | 【擂台】受到伤害增加1  (受到伤害增加【2.05%】，持续16秒) | 16 s | combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement | `1#1500\|2#0\|7#10000` |
| `500167004` | Damage | 【擂台】幼爪雷翼-雷击子弹-多段 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#53700\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `5102168` · JP 特性 · internal 霆羽

On first deployment, increases own CRIT Rate and CRIT DMG.

> On first deployment, increases own CRIT Rate by 10% and CRIT DMG by 20% for 15s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510216802` | ChangeProperty | 【擂台】暴击提升15% | 15 s | maxCount -1, combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |
| `510216803` | ChangeProperty | 【擂台】暴伤提升50% | 15 s | maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
