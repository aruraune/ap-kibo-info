# Tsurnefi — Kibo Arena

JP ツルネフィ · id `500048` · element Wood Attribute · tier 2 · race Fantasy, Spirit · role Healing

[← Tsurnefi](../kibo/Tsurnefi.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Flying Blade — Skill

id `5050013` · JP 飛刃 · internal 飞叶 · element Wood Attribute

Fires 3 flying blades at enemies, dealing Wood DMG on hit.

> Fires 3 leaves at enemies, dealing Wood DMG equal to 20% of ATK per 1 leaf that hits.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Energy Shot — Skill

id `5050014` · JP エネルギー弾 · internal 能量弹 · element Wood Attribute

Fires 1 Energy Shot that homes in on enemies and deals Wood DMG.

> Fires 1 Energy Shot that homes in on enemies and deals Wood DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## The Reverberation of Tsurnefi — Arena Special Skill

id `50004806` · JP ツルネフィの残響 · internal 蔓音回响 · element Wood Attribute

Grants allied Kibo on the field an effect that restores their this Kibo's Energy every 1s while waiting to be deployed. Stacks. Then changes the weather to "Breath of the Forest". "Breath of the Forest": Increases Wood DMG dealt by all Kibo and continuously restores their HP.

> Grants allied Kibo on the field 1 stack of an effect that restores 10 of their own Energy every 1s while waiting to deploy (max 3 stacks). Then resonates with the Star Vessels to change the weather to "Breath of the Forest" for 30s. "Breath of the Forest": All on-field Kibo deal 30% more Wood DMG and recover 0.2% of their Max HP every 2s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500048010` | Damage | 【擂台】森息天气-恢复 (0.5%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#20\|2#0\|7#10000` |
| `500048018` | Damage | 默认治疗 (234%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3900\|2#0\|7#10000` |
| `500048020` | ChangeProperty | 【擂台】蔓音花-提升后台回能 | -0.001 s | combineType Overlying, combineNumber 3, attributeID SPR_SEC_BACK, calculateType Extra, elementType ChangePropertyElement | `1#10\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020048` · JP 特性 · internal 木花苞

Increases nearby allied Kibo's ATK. Allied Wood Kibo also gain Healing Received. While off-field, continuously restores this Kibo's Energy.

> Increases nearby allied Kibo's ATK by 10%. Allied Wood Kibo also gain 15% Healing Received. While waiting to deploy, restores 25 own Energy per second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510200482` | ChangeProperty | 团结-加攻效果 (攻击力提升16%) | -0.001 s | combineType Cover, combineNumber 1, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#1000\|2#0\|7#10000` |
| `510200483` | ChangeProperty | 团结-加受治疗效果 (受治疗效果提升22%) | -0.001 s | combineType Cover, combineNumber 1, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement | `1#1500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
