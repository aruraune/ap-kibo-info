# Harcha — Kibo Arena

JP ハーチャ · id `500120` · element Wind · tier 2 · race Common · role Attack

[← Harcha](../kibo/Harcha.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Wind Shot — Skill

id `5040012` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing Wind DMG equal to 20% of ATK per 1 shot.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Wind Blade — Skill

id `5040013` · JP 風刃 · internal 风刃 · element Wind

Fires 1 Wind Blade forward, dealing Wind DMG to enemies.

> Sends 1 Wind Blade forward, dealing Wind DMG equal to 160% of ATK to enemies in its path.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Harcha's Charge — Arena Special Skill

id `50012006` · JP ハーチャの突撃 · internal 哈加冲锋 · element Wind

Charges forward and rams enemies, dealing Wind DMG on hit.

> Dashes forward and rams enemies, dealing up to 696% of ATK as Wind DMG to enemies in its path.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500120007` | Damage | 【擂台】野生哈加-专属2-哈加大冲锋 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#17400\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020360` · JP 特性 · internal 吸收

Reduces this Kibo's Max HP and increases its ATK. Restores its HP when it deals DMG.

> Reduces own Max HP by 10% and increases ATK by 10%. After dealing DMG to enemies, recovers HP equal to 3% of the DMG dealt.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `51020178` | ChangeProperty | 吸收 (自身造成伤害后会恢复该伤害20%的生命值。) | -0.001 s | combineType Cover, attributeID LEECH, calculateType Extra, elementType ChangePropertyElement | `1#300\|2#0\|7#10000` |
| `510203601` | ChangeProperty | 生命值下降15% | -0.001 s | combineType Block, attributeID MAXHP, calculateType Percentage, elementType ChangePropertyElement | `1#-1000\|2#0\|7#10000` |
| `510203602` | ChangeProperty | 攻击力上升20%。 | -0.001 s | combineType Block, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
