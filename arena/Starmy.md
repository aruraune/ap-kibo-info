# Starmy — Kibo Arena

JP スターミィ · id `500118` · element Light · tier 4 · race Unique, Beast · role Attack

[← Starmy](../kibo/Starmy.md) · [arena index](README.md)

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

## Glimmer of Starlight — Arena Special Skill

id `50011804` · JP 星灯りの煌めき · internal 星光璀璨 · element Light

Fires a barrage of starlight shots, dealing Light DMG to enemies. Deals additional DMG based on the target's "Corrosion" stacks. "Corrosion": Deals Non-elemental DMG and Fixed DMG to the target every 1s.

> Releases all stored starlight energy and fires starlight shots at enemies, dealing up to 542% of ATK as Light DMG. If an enemy hit has "Corrosion", deals additional Light DMG equal to 24% of ATK per 1 stack of "Corrosion". "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Cooldown in the Kibo Arena:** 8.833 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500118010` | Damage | 落星猫专属技能伤害（小） (6%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2500\|2#0\|7#10000` |
| `500118011` | Damage | 落星猫专属技能伤害（大） (40%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#9200\|2#0\|7#10000` |
| `500118013` | Damage | 【擂台】落星猫专属-根据敌人身上【腐蚀】层数额外加伤害（小） (每一层腐蚀，额外加自身5%物理攻击力的伤害) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2400\|2#0\|7#500360317\|9#2400` |
| `500118014` | Damage | 【擂台】落星猫专属-根据敌人身上【腐蚀】层数额外加伤害（大） (每一层腐蚀，额外加自身10%物理攻击力的伤害) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2400\|2#0\|7#500360317\|9#2400` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020753` · JP 特性 · internal 星落

Dealing DMG to an enemy has a chance to inflict "Corrosion". Continuously restores own Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second.

> Dealing DMG to an enemy has a 30% chance to inflict "Corrosion". While off-field, restores 25 Energy to self every second. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the target's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.
