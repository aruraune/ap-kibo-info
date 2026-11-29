# Halcy — Kibo Arena

JP ハルシィ · id `500044` · element Wind, Light · tier 5 · race Fantasy, Spirit · role Attack

[← Halcy](../kibo/Halcy.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Halcy's Phosphorus Powder — Arena Special Skill

id `50004405` · JP ハルシィの燐粉 · internal 浮蝶磷粉 · element Wind

Releases pollen, dealing Wind DMG and removing all "Corrosion" stacks from nearby Kibo. Based on the number of stacks removed, deals Wind DMG to enemy Kibo and heals allied Kibo. "Corrosion": Deals Non-elemental DMG and True DMG to the bearer every second. Stacks.

> Releases pollen, dealing Wind DMG equal to 162% of ATK and removing all "Corrosion" stacks from nearby Kibo. Per 1 stack removed, deals Wind DMG equal to 22% of ATK to enemy Kibo and restores HP to allied Kibo equal to 10% of ATK. "Corrosion": Each second, deals Non-elemental DMG equal to 0.4% of the bearer's Max HP, 20% of which is True DMG. Lasts 10s, max 20 stacks.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500044006` | ChangeProperty | 专属1-珍熠磷粉 加暴击 (15%) | 10 s | combineType Cover, combineNumber 1, frequency 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#2400\|2#0\|7#10000` |
| `500044011` | Damage | 【擂台】幻蝶基础伤害 (35%) | n/a | combineType Cover, elementType DamageElement | `1#16200\|2#0\|7#10000` |
| `500044012` | Damage | 【擂台】幻蝶-根据敌人【腐蚀】层数造成伤害 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2200\|2#0\|7#10000\|8#500360317\|9#2200` |
| `500044014` | Damage | 【擂台】幻蝶-根据友方【腐蚀】层数造成治疗 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1000\|2#0\|7#10000\|8#500360317\|9#1000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020185` · JP 特性 · internal 蝶舞

Each time "Corrosion" is removed, increases own ATK. Can stack. While off-field, continuously restores own Energy. "Corrosion": Deals Non-elemental DMG and guaranteed DMG to the target every second.

> Each 1 time "Corrosion" is removed, increases own ATK by 2% (max 20 stacks). While off-field, restores 25 own Energy per second. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510201851` | ChangeProperty | 森彩灵蝶-生命值下降 | -0.001 s | combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement | `1#-1500\|2#0\|7#10000` |
| `510201852` | ChangeProperty | 森彩灵蝶-攻击力上升 | -0.001 s | combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#3000\|2#0\|7#10000` |
| `510201854` | ChangeProperty | 森彩灵蝶-攻击力叠加 | -0.001 s | combineType Overlying, combineNumber 20, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#200\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
