# Flufous — Kibo Arena

JP フルーフォウス · id `500249` · element Lightning · tier 4 · race Unique, Beast · role Attack

[← Flufous](../kibo/Flufous.md) · [arena index](README.md)

*Skills and cooldowns used in Kibo Arena battles (`kiboSkillList`, `kiboBPropertyskillList`, `kiBoVersusCoolDown`).*

## Lightning Shot — Skill

id `5070012` · JP 雷弾 · internal 雷弹 · element Lightning

Fires 3 small Lightning Orbs, dealing Lightning DMG to enemies.

> Rapidly fires 3 small Lightning Orbs, each dealing Lightning DMG equal to 20% of ATK to enemies.

**Cooldown in the Kibo Arena:** 3 s · starts on cooldown for 1 s

## Explosive Lightning Shot — Skill

id `5070013` · JP 爆裂雷弾 · internal 爆裂雷弹 · element Lightning

Fires 1 Lightning Orb at enemies, dealing Lightning DMG.

> Fires 1 Thunder Ball, dealing up to 160% of ATK as Lightning DMG on hit.

**Cooldown in the Kibo Arena:** 8 s · starts on cooldown for 8 s

## Overload Discharge — Arena Special Skill

id `50024905` · JP オーバーロード放電 · internal 过载放电 · element Lightning

Rams enemies and releases a field of lightning, dealing Lightning DMG.

> Charges enemies and releases lightning energy, dealing up to 562% of ATK as Lightning DMG to enemies.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500249012` | Damage | 擂台-放电-电击冲击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#18200\|2#0\|7#10000` |
| `500249013` | Damage | 擂台-放电-最终冲击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#19800\|2#0\|7#10000` |
| `500249014` | Damage | 擂台-放电-球形闪电 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#9300\|2#0\|7#10000` |
| `500249015` | Damage | 擂台-放电-电流 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2360\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Trait — Arena Trait

id `5102249` · JP 特性 · internal 雷翼

Dealing DMG to enemies increases the Lightning DMG they take.

> Dealing DMG to an enemy increases the Lightning DMG that enemy takes by 20% for 10s.

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510224902` | ChangeProperty | 雷元素抗性下降30% | 10 s | combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-2000\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*
