# Waver — Kibo Arena

JP ウェイバー · id `500262` · element Water Attribute · tier 5 · race Unique, Beast · role One Hit

[← Waver](../kibo/Waver.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Water Shot — Skill

id `5020012` · JP 水弾 · internal 水弹 · element Water Attribute

Fires a Water Orb at enemies, dealing Water DMG.

> Fires 3 water balls at enemies, dealing Water DMG equal to 20% of ATK per 1 ball.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Water Bomb — Skill

id `5020013` · JP 水爆弾 · internal 水爆弹 · element Water Attribute

Fires a large water ball at enemies, dealing Water DMG.

> Fires 1 large Water Orb at the enemy, dealing Water DMG equal to 160% of ATK.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Wave Strike — Arena Special Skill

id `50026205` · JP 波の一撃 · internal 波波狸击 · element Water Attribute

Deals Water DMG to enemies multiple times.

> Attacks enemies ahead repeatedly, dealing up to 583% of ATK as Water DMG.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500262025` | Damage | 【正式】贝弗大师-专属2-奔流连击-第1&2击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#14400\|2#0\|7#10000` |
| `500262026` | Damage | 【正式】贝弗大师-专属2-奔流连击-第3击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#9000\|2#0\|7#10000` |
| `500262027` | Damage | 【正式】贝弗大师-专属2-奔流连击-第4击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#9800\|2#0\|7#10000` |
| `500262028` | Damage | 【正式】贝弗大师-专属2-奔流连击-第5击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#10700\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020263` · JP 特性 · internal 涟漪

When dealing DMG while "Soaked" is active, consumes "Soaked" and creates 1 ring of water at its location, dealing Water DMG to enemies and healing allied Kibo. "Soaked": A general Water effect. Some Kibo can use it to trigger stronger effects.

> When dealing DMG while "Soaked", consumes "Soaked" to create 1 expanding ring of water at its location. It deals Water DMG equal to 120% of ATK to enemies hit and restores HP to allied Kibo equal to 60% of this Kibo's ATK. Healing is 2 times as effective on itself. This effect can trigger up to 1 time every 4s. "Soaked": A common Water effect. Some Kibo can use it to trigger more powerful effects.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510202632` | Damage | 【擂台】河狸大师-涟漪水环-伤害 (216%伤害) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12000\|2#0\|7#10000` |
| `510202633` | Damage | 【擂台】河狸大师-涟漪水环-治疗 (39%攻击力) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#6000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
