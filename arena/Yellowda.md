# Yellowda — Kibo Arena

JP イエローダ · id `500932` · element Light · tier 5 · race Unique, Feather · role Support

[← Yellowda](../kibo/Yellowda.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Yellowda's Dash — Arena Special Skill

id `50093205` · JP イエローダのダッシュ · internal 耶罗冲刺 · element Light

Charges in the air, then dashes forward, dealing Light DMG to enemies along the path.

> Charges up in midair, then rushes forward, dealing Light DMG equal to 635% of ATK to enemies in its path.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500932002` | Damage | 【擂台】耶罗达-专属-光弹齐发-第一段伤害 (伤害基板) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#63500\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020933` · JP 特性 · internal 黄羽阿尔比特性

Increases this Kibo's Light DMG. Takes more Dark DMG and less DMG from other elements.

> Increases own Light DMG by 20%, reduces non-Dark DMG taken by 10%, and increases Dark DMG taken by 10%.
