# Vespervamp — Kibo Arena

JP ナイトフォール · id `500360` · element Dark, Wind · tier 6 · race Fantasy, Spirit · role Attack

[← Vespervamp](../kibo/Vespervamp.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Shadow Might — Skill

id `5090013` · JP 暗影の巨力 · internal 暗影巨力 · element Dark

Fires 1 shadow orb at the enemy, dealing Dark DMG.

> Fires 1 shadow orb at the enemy, dealing Dark DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Shadow Claw Strike — Arena Special Skill

id `50036004` · JP 暗影の爪撃 · internal 暗影爪袭 · element Dark

Charges at enemies and claws them repeatedly, dealing Dark DMG. Restores own HP based on the number of "Corrosion" stacks on both sides. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> Charges at enemies and claws them for up to 345% of ATK as Dark DMG. Then leaps and dives at the target, dealing up to 146% of ATK as Dark DMG. Each time this Kibo Special Skill hits, restores HP equal to 3% of own ATK per 1 stack of "Corrosion" on itself and the target. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Cooldown in the Kibo Arena:** 6 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500360305` | Damage | 【擂台】蝙蝠-快速三连抓-爪击1(宠物） (30%攻击力、击退2) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#6300\|2#0\|7#10000` |
| `500360307` | Damage | 【擂台】快速三连抓-砸地 (34%攻击力、击飞3) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#7800\|2#0\|7#10000` |
| `500360327` | Damage | 【擂台】怯影之翼-冲锋 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#14600\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020361` · JP 特性 · internal 暗影血翼

The lower its HP, the more its ATK increases. While off-field, continuously restores own Energy. When dealing Dark DMG to an enemy, applies 1 stack of "Corrosion" each to self and the enemy. "Corrosion": Deals Non-elemental DMG and guaranteed DMG to the target every second. Can stack.

> Increases own ATK by 0.3% for every 1% HP lost. While off-field, restores 25 Energy to self every second. When dealing Dark DMG to an enemy, inflicts 1 stack of "Corrosion" on self and enemy. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the target's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510468010` | Damage | 【擂台】怯影之翼-根据敌人【腐蚀】层数回血 (回复【敌人腐蚀层数】*30%攻击力的血量) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#0\|2#0\|7#10000\|8#500360317\|9#300` |
| `510468011` | Damage | 【擂台】怯影之翼-根据自己【腐蚀】层数回血 (回复【自己腐蚀层数】*30%攻击力的血量) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#0\|2#0\|7#10000\|8#500360317\|9#300` |
| `510468013` | ChangeProperty | 【擂台】怯影之翼-攻击力根据已损失血量增加 (每损失3%血量，加1.5%攻击力，最多150%攻击力) | 1 s | maxCount 9999, combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#3000\|2#3000\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
