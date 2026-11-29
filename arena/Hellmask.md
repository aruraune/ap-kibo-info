# Hellmask — Kibo Arena

JP 獄鬼面 · id `500321` · element Dark, Fire Attribute · tier 5 · race Fantasy, Spirit · role One Hit

[← Hellmask](../kibo/Hellmask.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Dark Star — Skill

id `5090012` · JP 暗星 · internal 暗星 · element Dark

Fires 3 dark stars at enemies, dealing Dark DMG.

> Fires 3 Dark Stars at enemies, dealing Dark DMG equal to 20% of ATK each.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Fireball — Skill

id `5010013` · JP 爆裂火球 · internal 爆裂火球 · element Fire Attribute

Fires a large Fireball at enemies, dealing Fire DMG.

> Fires 1 large Fireball at enemies, dealing Fire DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Hellfire Flash — Arena Special Skill

id `50032104` · JP 獄炎一閃 · internal 【擂台】狱火一闪 · element Dark

Releases a burst of energy around itself, then dashes forward and slashes enemies, dealing Dark DMG and increasing the Dark DMG they take. Deals heavy additional Dark DMG to enemies with at least 10 stacks of "Corrosion". "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> Detonates energy around self, dashes forward, and slashes enemies for up to 341% of ATK as Dark DMG. Finishes by detonating nearby flames for up to 121% of ATK as Dark DMG and increasing enemy Dark DMG Taken by 20% for 16s. On hit, if the enemy has at least 10 stacks of "Corrosion", removes all "Corrosion" stacks and deals DMG equal to 25% of the target's Max HP. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (max 20 stacks, lasts 10s).

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500321011` | Damage | 【擂台】狱鬼面 火圈  伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12100\|2#0\|7#10000` |
| `500321012` | Damage | 【擂台】狱鬼面 挥砍伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#6800\|2#0\|7#10000` |
| `500321013` | Damage | 【擂台】狱鬼面 最后收尾挥砍伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#6200\|2#0\|7#10000` |
| `500321014` | Damage | 【擂台】狱鬼面 最后收尾挥砍追加多段 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2000\|2#0\|7#10000` |
| `500321015` | Damage | 【擂台】狱鬼面 最后收尾挥砍追加多段击飞 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12100\|2#0\|7#10000` |
| `500321016` | ChangeProperty | 【擂台】狱鬼面使目标暗属性抗性下降 | 16 s | maxCount 9999, combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, elementType ChangePropertyElement | `1#-2000\|2#0\|7#10000` |
| `500321019` | Damage | 【擂台】狱鬼面引爆伤害 (200%目标最大生命值) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2500\|2#0\|7#10000` |
| `500321020` | Damage | 【擂台】冲刺伤害 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8400\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `510200639` · JP 特性 · internal 薄金鬼特性

When an attack hits an enemy, has a chance to inflict "Corrosion". Continuously restores own Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> On hit, has a 30% chance to inflict 1 stack of "Corrosion" on enemies. While off-field, restores 25 own Energy per second. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (lasts 10s, max 20 stacks).
