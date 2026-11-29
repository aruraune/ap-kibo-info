# Flaimo — Kibo Arena

JP フレイモ · id `500245` · element Fire Attribute · tier 5 · race Unique, Beast · role Attack

[← Flaimo](../kibo/Flaimo.md) · [arena index](README.md)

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

## Flaimo's Charge — Arena Special Skill

id `50024505` · JP フレイモの突撃 · internal 焰牛冲击 · element Fire Attribute

Sweeps ahead, dealing Fire DMG to enemies and inflicting "Ignite". "Ignite": Each time the target takes Fire DMG, deals additional Fire DMG 1 time.

> Charges up and swings a fist forward, dealing up to 504% of ATK as Fire DMG and inflicting "Ignite". "Ignite": Each time the target takes Fire DMG, it takes 1 additional instance of Fire DMG equal to 50% of the source Kibo's ATK.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500245021` | Damage | 【擂台】焰牛牛-专属1-火焰冲拳伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16800\|2#0\|7#10000` |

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
