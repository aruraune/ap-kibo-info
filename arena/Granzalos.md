# Granzalos — Kibo Arena

JP グランザロス · id `500053` · element Earth · tier 4 · race Unique, Scale · role Support

[← Granzalos](../kibo/Granzalos.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Rock Spike — Skill

id `5060011` · JP 岩錐 · internal 岩锥 · element Earth

Fires 3 stone spikes in succession, dealing Earth DMG to enemies.

> Fires 3 stone spikes forward in succession, dealing Earth DMG equal to 20% of ATK per 1 spike to enemies hit.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `506001101` | Damage | 【擂台】岩锥-伤害 (20%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` | `1#2000\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Stone Throw — Skill

id `5060012` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at the enemy, dealing Earth DMG equal to 160% of ATK on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Mountain-Piercing Strike — Arena Special Skill

id `50005353` · JP 山穿の猛撃 · internal 钻山猛击 · element Earth

Rams forward, dealing Earth DMG to enemies and shielding allied Kibo on the field.

> Rams forward with its armored head, dealing up to 419% of own ATK as Earth DMG to enemies ahead. Also shields allied Kibo on the field for 8% of this Kibo's Max HP for 10s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500053038` | Damage | 【擂台】专属-头甲轰击伤害 (53%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#41900\|2#0\|7#10000` |
| `500053043` | Shield | 护盾 (13%最大生命值) | n/a | combineType Coexist, combineNumber -1, elementType ShieldElement | `1#800\|2#10000\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020053` · JP 特性 · internal 坚甲

Increases this Kibo's DEF and shield effectiveness.

> Increases own DEF by 15% and shield effectiveness by 25%.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `51020034` | ChangeProperty | 钻山蜥-被动 (施加护盾增幅60%) | -0.001 s | combineType Cover, attributeID SHOOT_SHIELDUP, calculateType Extra, elementType ChangePropertyElement | `1#2500\|2#0\|7#10000` |
| `51020036` | ChangeProperty | 钻山蜥-被动 (防御力提升26%) | -0.001 s | combineType Cover, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#1500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
