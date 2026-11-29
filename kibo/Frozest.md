# Frozest

JP フローゼスト · id `500116` · element Ice · tier 1 · race Fantasy, Elemental · role Attack

> In a sense, Frozest embodies the will of ice. A symbol of stillness and cold, its body cannot be melted by any heat. It is considered the most perfect and most merciless of elemental incarnations.

[← index](../README.md) · [Kibo Arena version](../arena/Frozest.md)

## Special Skill

### Frost Spirit's Domain — Special Skill

id `50011602` · JP 霜霊の寒域 · internal 霜灵寒域 · element Ice

Attacks enemies for Ice DMG and increases their Ice DMG Taken. Also grants all allies 1 Ice Mark.

> Creates a frost field that deals {0} of ATK as Ice DMG to enemies nearby. Inflicts "Ice DMG Taken Up (S)" on enemies, increasing the Ice DMG they take by {1} for 16s. Grants all allies 1 Ice Mark.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 1550.5% | 4.5% |
| 2 | 1860.5% | 4.5% |
| 3 | 2325.7% | 4.5% |
| 4 | 2790.8% | 4.5% |
| 5 | 3100.9% | 4.5% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500116038` | Damage | 永冻灵偶-专属2 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#155050\|2#0\|7#10000` | `1#186050\|2#0\|7#10000` | `1#232570\|2#0\|7#10000` | `1#279080\|2#0\|7#10000` | `1#310090\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Ice Crystal Barrage — Skill

id `503122` · JP 氷晶連錐 · internal 冰晶散射 · element Ice

Rapidly fires several small Ice Pillars. After 2 attacks, the next attack fires 1 large Ice Crystal. It shatters on hit, scattering small Ice Crystals. The Ice Pillars and Ice Crystals of both sizes deal Ice DMG on hit.

> Quickly fires 3 small ice pillars. After 2 attacks, the next attack fires 1 large ice crystal that shatters on hit and scatters 4 small ice crystals. The pillars deal up to {0} of ATK as Ice DMG. The large crystal deals up to {1} of ATK as Ice DMG. The small crystals deal up to {2} of ATK as Ice DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 15.6% | 15.7% | 20.8% |
| 2 | 18.9% | 18.9% | 25.2% |
| 3 | 23.7% | 23.6% | 31.6% |
| 4 | 28.2% | 28.3% | 37.6% |
| 5 | 31.5% | 31.5% | 42% |

**Cooldown in battle:** 1 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50312202` | Damage | 【正式】冰锥浮游炮L2-小冰锥-伤害 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#520\|2#0\|3#0\|7#10000` | `1#630\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#940\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` |
| `50312203` | Damage | 【正式】L2版-冰浮游炮-大冰晶直击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2830\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` |
| `50312204` | Damage | 【正式】L2版-冰锥浮游炮-散射小冰晶 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#520\|2#0\|3#0\|7#10000` | `1#630\|2#0\|3#0\|7#10000` | `1#790\|2#0\|3#0\|7#10000` | `1#940\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Ice Pillar Beam Barrage — Skill

id `503132` · JP 氷柱連束 · internal 冰锥连束 · element Ice

Summons 1 Ice Pillar nearby that fires a beam at enemies. When the beam hits, summons 3 small Ice Pillars around the enemy that attack with smaller beams. Both beam sizes deal Ice DMG on hit.

> Summons 1 Ice Pillar nearby that fires a beam at the target, dealing up to {0} of ATK as Ice DMG to enemies hit. Also summons 3 small Ice Pillars around the target. They fire small beams that deal up to {1} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 42.6% | 42.3% | 0% |
| 2 | 51% | 51.3% | 0% |
| 3 | 63.9% | 63.9% | 0% |
| 4 | 76.8% | 76.5% | 0% |
| 5 | 85.2% | 85.5% | 0% |

**Cooldown in battle:** 6 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50313201` | Damage | 【正式】冰激光浮游炮-L2-大激光直击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1420\|2#0\|3#0\|7#10000` | `1#1700\|2#0\|3#0\|7#10000` | `1#2130\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#2840\|2#0\|3#0\|7#10000` |
| `50313202` | Damage | 【正式】激光浮游炮-L2-散射小激光伤害 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#470\|2#0\|3#0\|7#10000` | `1#570\|2#0\|3#0\|7#10000` | `1#710\|2#0\|3#0\|7#10000` | `1#850\|2#0\|3#0\|7#10000` | `1#950\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Frozest's Ice Strike — Co-op Attack

id `50011604` · JP フローゼストの氷撃 · internal 霜灵冰击 · element Ice

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Fires 1 ice spike at enemies, dealing {0} of ATK as Ice DMG and heavy damage to their Posture Gauge.

| Lv | {0} |
|---|---|
| 1 | 251.1% |
| 2 | 351.6% |
| 3 | 452% |
| 4 | 552.5% |
| 5 | 652.9% |

**Cooldown in battle:** 5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500116047` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 冰-解密技能 — world skill: Attack

id `503101` · element Ice

*No in-game name or description: the game has no player text for this skill.*

Ice Puzzle Skill

> Ice Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-冰 — world skill: Mining

id `700106`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-冰 — world skill: Swift Step

id `700206`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-冰 — slot 506

id `700306`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 宠物大招瞬移 — helper (blink)

id `50011603`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Energy Body — Trait

id `5101302` · JP エネルギー体 · internal 能量体

Increases this Kibo's and partner Energy recovery rate by 12%.

> Increases this Kibo's and partner Energy recovery rate by 12%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510130201` | ChangeProperty | 自身与搭档角色能量回复增幅增加12%。 | -0.001 s | combineType Cover, attributeID SPGETUP, calculateType Extra, elementType ChangePropertyElement | `1#1200\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Energy_Body.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Fierce I](../factors/Fierce_I.md) (`532050`)
- Innate factor pool: [Fierce II](../factors/Fierce_II.md) (`532051`)
- Innate factor pool: [Fierce III](../factors/Fierce_III.md) (`532052`)
- Innate factor pool: [Frugal I](../factors/Frugal_I.md) (`532068`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Innate factor pool: [Frugal III](../factors/Frugal_III.md) (`532070`)
- Recommended: [Competitive I](../factors/Competitive_I.md) (`533010`)
- Recommended: [Competitive II](../factors/Competitive_II.md) (`533011`)
- Recommended: [Competitive III](../factors/Competitive_III.md) (`533012`)
- Recommended: [Formidable I](../factors/Formidable_I.md) (`533034`)
- Recommended: [Formidable II](../factors/Formidable_II.md) (`533035`)
- Recommended: [Formidable III](../factors/Formidable_III.md) (`533036`)
- Recommended: [Gentle I](../factors/Gentle_I_533082.md) (`533082`)
- Recommended: [Gentle II](../factors/Gentle_II_533083.md) (`533083`)
- Recommended: [Gentle III](../factors/Gentle_III_533084.md) (`533084`)
- Recommended: [Vigorous I](../factors/Vigorous_I.md) (`533085`)
- Recommended: [Vigorous II](../factors/Vigorous_II.md) (`533086`)
- Recommended: [Vigorous III](../factors/Vigorous_III.md) (`533087`)
