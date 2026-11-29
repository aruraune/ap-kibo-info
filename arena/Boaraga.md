# Boaraga — Kibo Arena

JP ボアラーガ · id `500025` · element Lightning, Earth · tier 5 · race Unique, Beast · role Support

[← Boaraga](../kibo/Boaraga.md) · [arena index](README.md)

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

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Raga's Charge — Arena Special Skill

id `50002509` · JP ラーガの猛進 · internal 拉加冲锋 · element Lightning

Grants this Kibo a shield, then cloaks itself in lightning and charges forward, dealing Lightning DMG to enemies. It explodes at the end of the charge, dealing Lightning DMG to nearby enemies. Also summons several slow-moving Lightning Orbs that deal Lightning DMG on hit.

> Gains a shield equal to 5% of Max HP for 10s. Then charges forward wreathed in lightning, dealing Lightning DMG equal to 157% of ATK. Explodes at the end, dealing Lightning DMG equal to 157% of ATK to nearby enemies. Also summons several slow-moving Thunder Balls for 5s. Each deals Lightning DMG equal to 18% of ATK on hit.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500025025` | Damage | 【擂台】狂雷冲锋 (专属) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#15700\|2#0\|7#10000` |
| `500025026` | Shield | 【擂台】猪古力专属-自身护盾 (10%最大生命值) | n/a | combineType Coexist, combineNumber -1, elementType ShieldElement | `1#500\|2#10000\|7#10000` |
| `500025027` | Damage | 【擂台】专属-残留雷球子弹伤害 (9%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1800\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020231` · JP 特性 · internal 静电表皮

Increases this Kibo's CRIT Rate. The first time HP drops below 50%, gains a shield, increases this Kibo's CRIT Rate further, and reduces DMG taken. Continuously restores this Kibo's Energy while off-field.

> Increases own CRIT Rate by 5%. The first time own HP drops below 50%, gains a shield equal to 10% of Max HP for 10s. Also gains another 5% CRIT Rate and takes 5% less DMG. While off-field, restores 25 own Energy per second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510202311` | ChangeProperty | 【擂台】铁鬃霸主-野性迸发-基础暴击提升 (暴击率提升10%) | -0.001 s | combineType Cover, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#500\|2#0\|7#10000` |
| `510202313` | Shield | 【擂台】铁鬃霸主-血量低于50%触发护盾 (10%护盾) | n/a | combineType Coexist, combineNumber -1, elementType ShieldElement | `1#1000\|2#10000\|7#10000` |
| `510202314` | ChangeProperty | 【擂台】铁鬃霸主-血量低于50%额外暴击 (5%) | -0.001 s | combineType Cover, combineNumber 1, attributeID CRI, calculateType Extra, elementType ChangePropertyElement | `1#500\|2#0\|7#10000` |
| `510202315` | ChangeProperty | 【擂台】铁鬃霸主-血量低于50%额外减伤 (5%) | -0.001 s | combineType Cover, combineNumber 1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement | `1#500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
