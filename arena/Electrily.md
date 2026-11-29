# Electrily — Kibo Arena

JP エレキリー · id `500069` · element Lightning, Light · tier 6 · race Unique, Molt · role Attack

[← Electrily](../kibo/Electrily.md) · [arena index](README.md)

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

## Playful Spin — Arena Special Skill

id `50006904` · JP 無邪気な回旋 · internal 稚气回旋 · element Lightning

Increases this Kibo's CRIT Rate, then slashes ahead repeatedly, dealing Lightning DMG to enemies.

> Increases own CRIT Rate by 20% for 4s. Then slashes ahead repeatedly, dealing up to 438% of ATK as Lightning DMG. This DMG ignores 25% of enemy DEF.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500069007` | Damage | 【擂台】旋转挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12600\|2#0\|7#10000` |
| `500069008` | Damage | 【擂台】旋转挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#14600\|2#0\|7#10000` |
| `500069009` | Damage | 【擂台】旋转挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16600\|2#0\|7#10000` |
| `500069011` | ChangeProperty | 【擂台】导电螳-专属期间暴击率提升 (15%) | 4 s | combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020070` · JP 特性 · internal 电能护盾

This Kibo gains a shield when it lands a critical hit.

> Scoring a critical hit grants self a shield equal to 8% of Max HP for 10s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510200702` | Shield | 【擂台】电锯螳-特性护盾 (2%最大生命值) | n/a | combineType Coexist, combineNumber -1, elementType ShieldElement | `1#800\|2#10000\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
