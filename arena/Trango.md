# Trango — Kibo Arena

JP トランゴ · id `500206` · element Light · tier 3 · race Unique, Scale · role Support

[← Trango](../kibo/Trango.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Light Orb Barrage — Skill

id `5080012` · JP 光体連射 · internal 光体连射 · element Light

Launches 3 radiant projectiles at the target, dealing Light DMG.

> Focuses radiant energy and fires 3 light orbs at the target, dealing Light DMG equal to 20% of ATK per 1 orb on hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Light Orb Follow-Up — Skill

id `5080013` · JP 光体追撃 · internal 光体追击 · element Light

Fires a homing light orb at the enemy, dealing Light DMG.

> Focuses radiant energy and fires a homing orb at enemies, dealing up to 160% of ATK as Light DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Earthquake Reverberation — Arena Special Skill

id `50020605` · JP 地揺れの残響 · internal 震地回响 · element Light

Deals Light DMG to nearby enemies and shields allied Kibo on the field. Allied Kibo with this shield deal more Light DMG.

> Stomps the ground for Light DMG equal to 172% of ATK to nearby enemies. Also grants on-field allied Kibo a shield equal to 8% of their individual Max HP for 10s. While shielded, they deal 20% more Light DMG.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500206007` | Shield | 【擂台】驮驮回响 护盾效果 | n/a | combineType Coexist, combineNumber -1, elementType ShieldElement | `1#800\|2#10000\|7#10000` |
| `500206008` | ChangeProperty | 【擂台】驮驮回响 加伤效果 | 10 s | combineType Cover, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, checkType Away, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |
| `500206009` | Damage | 【擂台】驮驮回响伤害 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#17200\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020206` · JP 特性 · internal 光肤

Reduces own ATK and increases allied Kibo's DEF and Light DMG.

> Reduces own ATK by 10%, increases allied Kibo DEF by 20%, and increases their Light DMG dealt by 10%.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510202061` | ChangeProperty | 驮驮龙-攻击力降低 | -0.001 s | combineType Cover, frequency 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#-1000\|2#0\|7#10000` |
| `510202062` | ChangeProperty | 驮驮龙-防御力提升 | -0.001 s | combineType Cover, frequency 1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#2000\|2#0\|7#10000` |
| `510202063` | ChangeProperty | 驮驮龙-光属伤害提升 | -0.001 s | combineType Cover, frequency 1, attributeID LIGHT_SHOOTDMGUP, calculateType Extra, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
