# Leoburn — Kibo Arena

JP レオバーンド · id `500216` · element Fire Attribute · tier 5 · race Unique, Beast · role Attack

[← Leoburn](../kibo/Leoburn.md) · [arena index](README.md)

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

## Explosive Claws — Arena Special Skill

id `50021605` · JP 爆破の爪 · internal 爆破爪 · element Fire Attribute

Attacks enemies for Fire DMG.

> Strikes forward with sharp claws, dealing up to 676% of ATK as Fire DMG to enemies.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500216012` | Damage | 【擂台】烈豹-专属1-爆破爪小伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8131\|2#0\|7#10000` |
| `500216013` | Damage | 【擂台】烈豹-专属1-爆破爪小伤害-大音效 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#67600\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020216` · JP 特性 · internal 烈焰爪

Increases this Kibo's ATK and reduces this Kibo's DEF. While off-field, continuously restores this Kibo's Energy. At the start of combat, gains additional continuous Energy recovery.

> Increases own ATK by 20% and reduces own DEF by 10%. While off-field, restores 25 Energy to self every second. At the start of battle, restores an additional 20 Energy to self every second for 10s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510202161` | ChangeProperty | 【擂台】烈豹-攻击力提升 (攻击力上升30%) | -0.001 s | combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |
| `510202162` | ChangeProperty | 【擂台】烈豹-防御力下降 (防御力下降10%。) | -0.001 s | combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#-1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
