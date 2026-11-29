# Reemo — Kibo Arena

JP リーモ · id `500164` · element Lightning · tier 2 · race Fantasy, Spirit · role Support

[← Reemo](../kibo/Reemo.md) · [arena index](README.md)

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

## Reemo's Melody — Arena Special Skill

id `50016405` · JP リーモの旋律 · internal 雷灵旋律 · element Lightning

Plays a thunderous note, increasing DMG dealt by allied Lightning Kibo on the field.

> Plays a thunderous note, increasing Lightning DMG dealt by on-field allied Kibo by 20% for 15s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500164008` | ChangeProperty | 增加雷属性增伤 (专属1) | 16 s | combineType Overlying, combineNumber 3, attributeID ELEC_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#7200\|2#1350\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020166` · JP 特性 · internal 电蕊

While off-field, continuously restores this Kibo's Energy.

> While off-field, restores 25 own Energy per second.
