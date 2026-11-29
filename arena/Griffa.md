# Griffa — Kibo Arena

JP グリファ · id `500054` · element Wind, Light · tier 6 · race Unique, Beast · role Attack

[← Griffa](../kibo/Griffa.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Wind Blade — Skill

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Wing Charge — Arena Special Skill

id `50005404` · JP 羽翼の突撃 · internal 羽翼攻击 · element Wind

Fires feathers ahead, dealing Wind DMG and restoring this Kibo's Energy.

> Fires 6 feathers forward, dealing Wind DMG equal to 48% of ATK per 1 feather to enemies. Restores 100 Energy to self.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500054002` | Damage | 【擂台】羽翼攻击-子弹伤害 (风属性伤害) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#4800\|2#0\|7#10000` |
| `500054003` | Sp | 【擂台】鹰嘴兽-大招回能 | n/a | combineType Cover, elementType SpElement | `1#100\|2#0\|7#10000` |
| `500056012` | Sp | 【擂台】风翼狮鹫-大招回能 | n/a | combineType Cover, elementType SpElement | `1#100\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020056` · JP 特性 · internal 狂风不息

Gains 1 stack of "Stored Wind" each time a Kibo Special Skill is used. Can stack. At certain stack counts, "Stored Wind" enhances that Kibo Special Skill. "Stored Wind": Each 1 stack increases the holder's Kibo Special Skill DMG and Energy recovery.

> Gains 1 stack of "Stored Wind" each time a Kibo Special Skill is used (max 20 stacks). At certain stack counts, "Stored Wind" enhances that Kibo Special Skill: 5 stacks: When using a Special Skill, summons 1 additional tornado that moves toward the target, dealing Wind DMG equal to 160% of ATK. 10 stacks: When using a Special Skill, summons 1 additional tornado that moves toward the target, dealing Wind DMG equal to 160% of ATK. 15 stacks: All DMG dealt gains 20% DEF Penetration. "Stored Wind": Each 1 stack increases Kibo Special Skill DMG by 1.5% and Energy recovery by 10%.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510200561` | ChangeProperty | 【擂台】风翼狮鹫-狂风不息-特技伤害增加 | -0.001 s | combineType Overlying, combineNumber 20, frequency 1, attributeID SHOOT_DMGUP, calculateType Extra, checkType Away, elementType ChangePropertyElement | `1#150\|2#0\|7#10000` |
| `510200562` | Buff | 【擂台】风翼狮鹫-狂风不息-特技回能提升（纯层数） | -0.001 s | combineType Overlying, combineNumber 20, elementType BuffElement | `1#300\|2#0\|7#10000` |
| `510200564` | Damage | 【擂台】风翼狮鹫-狂风不息-伤害 | n/a | combineType Cover, elementType DamageElement | `1#4000\|2#0\|7#10000` |
| `510200567` | ChangeProperty | 【擂台】风翼狮鹫-狂风不息-防御穿透 | -0.001 s | combineType Cover, frequency 1, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |
| `510200570` | Sp | 【擂台】风翼狮鹫-狂风不息-特技回能（实际增加） | n/a | combineType Cover, elementType SpElement | `1#10\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
