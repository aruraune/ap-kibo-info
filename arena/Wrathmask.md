# Wrathmask — Kibo Arena

JP 憤怨坊 · id `500320` · element Dark, Fire Attribute · tier 5 · race Fantasy, Spirit · role Attack

[← Wrathmask](../kibo/Wrathmask.md) · [arena index](README.md)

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

## Hellfire Burst — Arena Special Skill

id `50032004` · JP 獄炎爆発 · internal 【擂台】专属1 · element Dark

Releases a burst of power that deals Dark DMG to nearby enemies and increases the Dark DMG they take.

> Detonates energy around self and breathes flames ahead, dealing up to 445% of ATK as Dark DMG. Enemies hit take 20% more Dark DMG for 16s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500320008` | Damage | 【擂台】嗔怨坊火圈 爆第一下 伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12100\|2#0\|7#10000` |
| `500320009` | Damage | 【擂台】嗔怨坊 火  伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8000\|2#0\|7#10000` |
| `500320010` | Damage | 【擂台】嗔怨坊 火圈  伤害持续 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#7800\|2#0\|7#10000` |
| `500320012` | ChangeProperty | 【擂台】狱鬼面减少10%暗属性抗性debuff | 16 s | maxCount 9999, combineType Cover, combineNumber 1, attributeID DARK_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `510200639` · JP 特性 · internal 薄金鬼特性

When an attack hits an enemy, has a chance to inflict "Corrosion". Continuously restores own Energy while off-field. "Corrosion": Deals Non-elemental DMG and True DMG to the target every second. Stacks.

> On hit, has a 30% chance to inflict 1 stack of "Corrosion" on enemies. While off-field, restores 25 own Energy per second. "Corrosion": Deals Non-elemental DMG equal to 0.4% of the target's Max HP every second. Of that, 20% is guaranteed DMG (lasts 10s, max 20 stacks).
