# Downybrinny — Kibo Arena

JP モフリーネ · id `500313` · element Light, Fire Attribute · tier 9 · race Unique, Beast · role Support

[← Downybrinny](../kibo/Downybrinny.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Fluff Bomb — Arena Special Skill

id `50031305` · JP もふもふ爆弾 · internal 绒心炸弹 · element Light

Throws a flurry of bombs forward, dealing Light DMG to enemies across a wide area.

> Throws a flurry of fluffy bombs forward, dealing up to 830% of ATK as Light DMG to enemies in a wide area.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500313010` | Damage | 【擂台】绒心扩散爆-冲撞伤害 (70%-光-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#4000\|2#0\|7#10000` |
| `500313011` | Damage | 【擂台】绒心扩散爆-伤害 (35%-光-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020755` · JP 特性 · internal 绒心能量

While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery. Increases this Kibo's ATK when deployed.

> While off-field, restores 25 own Energy per second. At the start of combat, also restores 20 own Energy per second for 10s. When deployed, increases own ATK by 20% for 10s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510755001` | ChangeProperty | 【擂台】绒心布里尼-加攻 (攻击力上升27%。) | 10 s | combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
