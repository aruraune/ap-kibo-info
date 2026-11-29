# Taurick — Kibo Arena

JP タウリック · id `500246` · element Fire Attribute · tier 5 · race Unique, Beast · role Attack

[← Taurick](../kibo/Taurick.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Fireball — Skill

id `5010012` · JP ファイアボール · internal 火球 · element Fire Attribute

Launches a small homing Fireball that deals Fire DMG.

> Fires 3 small homing Fireballs, dealing Fire DMG equal to 20% of ATK per 1 Fireball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Taurick's Assault — Arena Special Skill

id `50024610` · JP タウリックの突撃 · internal 烈焰冲击 · element Fire Attribute

Sweeps ahead, dealing Fire DMG to enemies and inflicting "Ignite". "Ignite": Each time the target takes Fire DMG, deals additional Fire DMG 1 time.

> Builds up power and punches forward, dealing up to 546% of ATK as Fire DMG to enemies and inflicting "Ignite". "Ignite": Every time the target takes Fire DMG, it takes 1 additional hit of Fire DMG equal to 50% of the inflicting Kibo's ATK.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500246032` | Damage | 【擂台正式】烈焱奇力-专属1-烈焱冲拳 (63%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#18200\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020246` · JP 特性 · internal 焰拳

Increases its Kibo Special Skill DMG, but takes DMG each time a Kibo Special Skill is used. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> Increases own Kibo Special Skill DMG by 30%. Each use of a Kibo Special Skill deals damage to this Kibo equal to 10% of its Max HP. While waiting to be deployed, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `51020146` | ChangeProperty | 猛力燃焰Ⅲ-大招伤害上升 (40%) | -0.001 s | combineType Cover, combineNumber -1, attributeID SHOOT_DMGUP, calculateType Extra, elementType ChangePropertyElement | `1#3000\|2#0\|7#10000` |
| `51020148` | Damage | 猛力燃焰Ⅲ-减少自身最大生命值伤害 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
