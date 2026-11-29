# Sweega

JP スウィーガ · id `500092` · element Wind · tier 3 · race Unique, Beast · role Attack

> Sweega is supple and quick, and a common sight in the wilderness. A young Sweega doesn't stand out on its own, but these Kibo travel and hunt in packs, making them formidable predators.

[← index](../README.md) · [Kibo Arena version](../arena/Sweega.md)

## Special Skill

### Spiral Wind Blade — Special Skill

id `50009203` · JP 螺旋風刃 · internal 风刃 · element Wind

Attacks enemies for Wind DMG.

> Swings its tail to fire 1 Spiral Wind Blade, dealing {0} of ATK as Wind DMG to enemies every 0.5s for 3s.

| Lv | {0} |
|---|---|
| 1 | 174.5% |
| 2 | 209.4% |
| 3 | 261.8% |
| 4 | 314.1% |
| 5 | 349% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500092001` | Damage | 伶牙狼-专属-子弹伤害 (伤害基板) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#17450\|2#0\|7#10000` | `1#20940\|2#0\|7#10000` | `1#26180\|2#0\|7#10000` | `1#31410\|2#0\|7#10000` | `1#34900\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Wind Fang — Skill

id `504003` · JP 風の牙 · internal 风牙 · element Wind

Attacks enemies ahead, dealing Wind DMG.

> Attacks enemies ahead, dealing {0} of ATK as Wind DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.2% | 0% | 0% |
| 3 | 59% | 0% | 0% |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.7% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701304` | Damage | 【正式】风牙-伤害 (35%-风属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5900\|2#0\|3#0\|7#10000` | `1#7080\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Wind Shot — Skill

id `504034` · JP 風弾 · internal 风弹 · element Wind

Fires 3 Breeze Shots, dealing Wind DMG to enemies.

> Fires 3 Breeze Shots at enemies, dealing {0} of ATK as Wind DMG per 1 shot.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 7.3% | 0% | 0% |
| 2 | 8.7% | 0% | 0% |
| 3 | 10.9% | 0% | 0% |
| 4 | 13.1% | 0% | 0% |
| 5 | 14.6% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50403401` | Damage | 【正式】小风弹-伤害 (35%-风属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#730\|2#0\|3#0\|7#10000` | `1#870\|2#0\|3#0\|7#10000` | `1#1090\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1460\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Sweega's Bite — Co-op Attack

id `50009202` · JP スウィーガの噛みつき · internal 伶牙扑咬 · element Wind

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Pounces at the enemy and bites, dealing {0} of ATK as Wind DMG and heavy damage to its Posture Gauge.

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
| `500092000` | Damage | 宠物迅狼合击技能（击破break） | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 风-解密技能 — world skill: Attack

id `504101` · element Wind

*No in-game name or description: the game has no player text for this skill.*

Wind Puzzle Skill

> Wind Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-风 — world skill: Mining

id `700103`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-风 — world skill: Swift Step

id `700203`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-风 — slot 506

id `700303`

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

id `50009201`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Hunter's Nose — Trait

id `5101209` · JP ハンターの嗅覚 · internal 猎手嗅觉

Deals 14% more DMG to targets taking damage over time.

> Deals 14% more DMG to targets taking damage over time.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510120901` | ChangeProperty | 猎手嗅觉 (目标有负面状态时，伤害提升15%;) | -0.001 s | maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID SHOOT_DMGUP, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#1400\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Hunters_Nose.md)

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
- Innate factor pool: [Jovial I](../factors/Jovial_I.md) (`532044`)
- Innate factor pool: [Jovial II](../factors/Jovial_II.md) (`532045`)
- Innate factor pool: [Jovial III](../factors/Jovial_III.md) (`532046`)
- Recommended: [Witty I](../factors/Witty_I.md) (`533031`)
- Recommended: [Witty II](../factors/Witty_II.md) (`533032`)
- Recommended: [Witty III](../factors/Witty_III.md) (`533033`)
- Recommended: [Agile I](../factors/Agile_I.md) (`533001`)
- Recommended: [Agile II](../factors/Agile_II.md) (`533002`)
- Recommended: [Agile III](../factors/Agile_III.md) (`533003`)
- Recommended: [Perceptive I](../factors/Perceptive_I.md) (`533076`)
- Recommended: [Perceptive II](../factors/Perceptive_II.md) (`533077`)
- Recommended: [Perceptive III](../factors/Perceptive_III.md) (`533078`)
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
