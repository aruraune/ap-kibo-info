# Clodime — Kibo Arena

JP クロディーメ · id `500399` · element Water Attribute · tier 5 · race Unique, Beast · role Healing

[← Clodime](../kibo/Clodime.md) · [arena index](README.md)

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

## Life-Giving Cotton — Arena Special Skill

id `50039904` · JP 命育む綿花 · internal 绽源之云 · element Water Attribute

Continuously heals allied Kibo in the area and increases their Healing Received.

> Continuously heals allied Kibo in the area for 10s. Restores HP equal to 40% of this Kibo's ATK 1 time per second. Also increases the target's Healing Received by 15% for 10s.

**Cooldown in the Kibo Arena:** 12 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500399005` | Damage | 【擂台】浮云-周期性治疗+表现 | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#4000\|2#0\|7#10000` |
| `500399006` | ChangeProperty | 受治疗效果上升 | 10 s | combineType Cover, combineNumber -1, frequency 99999, attributeID SUFFER_HEALUP, calculateType Extra, elementType ChangePropertyElement | `1#1500\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `51020399` · JP 特性 · internal 治愈云朵

Continuously restores HP to allied Kibo on the field.

> While on the field, continuously heals on-field allied Kibo. Restores HP equal to 10% of this Kibo's ATK 1 time every 2s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510203992` | Damage | 【擂台】浮云-恢复 (回复10%攻击力的生命值) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
