# Draphy — Kibo Arena

JP ドラフィ · id `500764` · element Fire Attribute · tier 6 · race Unique, Scale · role Attack

[← Draphy](../kibo/Draphy.md) · [arena index](README.md)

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

## Blaze Barrage — Arena Special Skill

id `50076410` · JP 烈焔掃射 · internal 烈焰扫射 · element Fire Attribute

Hits enemies repeatedly, dealing Fire DMG. Enhances this skill once "Ragefire" reaches the required amount. "Ragefire": Increases the target's Max HP.

> Enemies caught in the sweep take up to 7.2% of this Kibo's Max HP as Fire Damage. The skill gains additional effects at these "Fury" thresholds: 60 stacks: The flames leave embers in their path. After the sweep, the embers explode, dealing additional Fire Damage equal to 14% of this Kibo's Max HP to enemies in range. 120 stacks: The additional effect deals Fire Damage that ignores DEF. 180 stacks: All damage from this skill is Fire Damage that ignores DEF. "Fury": Each stack increases the holder's Max HP by 1.5%.

**Cooldown in the Kibo Arena:** 4.133 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500764024` | Damage | 【擂台】喷射火焰伤害 (20%最大生命) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#720\|2#0` |
| `500764025` | Damage | 【擂台】爆炸-伤害 (11%最大生命值) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1400\|2#0` |
| `500764026` | Damage | 【擂台】爆炸-伤害（强化真伤） (真伤由于功能限制吃不到部分增伤，先用100%防御穿透的方式做真伤) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1400\|2#0` |
| `500764027` | Damage | 【擂台】喷射火焰伤害（强化真伤） (真伤由于功能限制吃不到部分增伤，先用100%防御穿透的方式做真伤) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#720\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020764` · JP 特性 · internal 龙怒

Accumulates "Smoldering Ragefire" whenever it takes DMG. Using a Kibo Special Skill consumes all accumulated "Smoldering Ragefire" and grants the same number of "Ragefire" stacks. "Ragefire": Increases Max HP.

> Gains 1 stack of "Smoldering Ragefire" each time it takes DMG. Using a Kibo Special Skill consumes all "Smoldering Ragefire" and grants the same number of "Ragefire" stacks. "Ragefire": Increases Max HP by 1.5% per 1 stack.
