# Rageshark — Kibo Arena

JP レイジャーク · id `500294` · element Water Attribute, Fire Attribute · tier 5 · race Unique, Scale · role Attack

[← Rageshark](../kibo/Rageshark.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Rageshark's Dive — Arena Special Skill

id `50029410` · JP レイジャークの潜行 · internal 潜行烈鲨 · element Water Attribute

Swims forward and rams enemies, dealing Water DMG. For a short time afterward, dealing DMG to an enemy affected by "Damp" removes the effect and deals additional Water DMG. "Damp": A shared Water effect. Some Kibo can use it to trigger other powerful effects.

> Swims forward close to the ground, then bursts out and rams enemies, dealing up to 431% of ATK as Water DMG. For a short time afterward, dealing DMG to an enemy affected by "Soaked" removes that effect and deals additional Water DMG equal to 70% of ATK. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500294405` | Damage | 【擂台】专属1-潜行爆击-挥砍 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#20400\|2#0\|7#10000` |
| `500294406` | Damage | 【擂台】专属1-潜行爆弹-撞击-水 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#43100\|2#0\|7#10000` |
| `500294409` | Damage | 【擂台】烈猛鲨-对【湿润】额外伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#7000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `510200295` · JP 特性 · internal 水火不容

Each use of a Kibo Special Skill increases this Kibo's ATK. Stacks. Continuously restores this Kibo's Energy while off-field.

> Each use of a Kibo Special Skill increases own ATK by 5% (max 10 stacks, lasts 15s). While waiting to deploy, restores 25 own Energy per second.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `101003229` | Damage | 【擂台】猎燃狂鲨引爆伤害 (160%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16000\|2#0\|7#10000` |
| `510200297` | ChangeProperty | 猎燃狂鲨加攻击 | 15 s | combineType Overlying, combineNumber 10, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
