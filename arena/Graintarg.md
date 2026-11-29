# Graintarg — Kibo Arena

JP グレイターグ · id `500421` · element Wood Attribute, Earth · tier 5 · race Unique, Scale · role Healing

[← Graintarg](../kibo/Graintarg.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Sowing Season — Arena Special Skill

id `50042104` · JP 種まきの季節 · internal 播种季节 · element Wood Attribute

Fires wheat seeds, restoring Energy and HP to nearby allied Kibo. Also grants on-field allied Kibo an effect that restores their this Kibo's Energy every 1s while waiting to deploy. Can stack.

> Fires wheat seeds that restore HP equal to 2% of this Kibo's Max HP and 18 Energy to nearby allied Kibo, a total of 5 times. Also grants on-field allied Kibo 1 stack of a buff that restores 10 of their own Energy per second while off-field (max 3 stacks).

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500421005` | Sp | 【擂台】粒粒大王-增加能量 (20) | n/a | maxCount 1, combineType Cover, combineNumber 1, elementType SpElement | `1#18\|2#0\|7#10000` |
| `500421006` | Damage | 【擂台】粒粒大王-回复生命 (5%最大生命值) | n/a | maxCount 1, combineType Cover, combineNumber -1, elementType DamageElement | `1#200\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020421` · JP 特性 · internal 播种

While on-field, periodically restores Deployment Cost.

> While on-field, restores 1 Deployment Cost every 15s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510204211` | ChangeProperty | 【擂台】粒粒大王-生命值上升15% | -0.001 s | combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
