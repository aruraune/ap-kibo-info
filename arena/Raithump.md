# Raithump — Kibo Arena

JP ライドン · id `500576` · element Lightning, Earth · tier 5 · race Unique, Beast · role Attack

[← Raithump](../kibo/Raithump.md) · [arena index](README.md)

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

## Raithump's Thunderclap — Arena Special Skill

id `50057604` · JP ライドンの霹靂 · internal 霹雳咚咚 · element Lightning

Slams the ground, dealing Lightning DMG to enemies and granting this Kibo a shield. Also summons several orbiting Lightning Orbs, dealing Lightning DMG to enemies hit.

> Slams the ground, dealing up to 218% of ATK as Lightning DMG to enemies and granting self a shield equal to 10% of Max HP for 10s. Also summons multiple orbiting Lightning Orbs for 5s. They deal Lightning DMG equal to 60% of ATK to enemies hit.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500576002` | Damage | 【擂台】雷咚咚-专属1-雷落之力 踩踏伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#21800\|2#0\|7#10000` |
| `500576004` | Shield | 【擂台】雷咚咚专属-自身护盾 (10%最大生命值) | n/a | combineType Coexist, combineNumber -1, elementType ShieldElement | `1#1000\|2#10000\|7#10000` |
| `500576005` | Damage | 【擂台】雷咚咚-专属1-霹雳咚咚 环绕子弹伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#6000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020082` · JP 特性 · internal 雷冠

Increases this Kibo's Max HP. Increases this Kibo's CRIT Rate each time it takes DMG. Can stack.

> Increases own Max HP by 10%. Taking DMG increases own CRIT Rate by 2% for 10s. Max 10 stacks.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510200821` | ChangeProperty | 【擂台】雷冠牦-生命值上升 (10%) | -0.001 s | combineType Cover, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |
| `510200823` | ChangeProperty | 【擂台】雷冠-暴击率上升2% | 10 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#200\|2#0\|7#10000` |
| `510200824` | ChangeProperty | 【擂台】雷冠-暴击伤害上升1% | -0.001 s | combineType Overlying, combineNumber 12, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement | `1#400\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
