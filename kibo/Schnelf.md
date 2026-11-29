# Schnelf

JP シュネルフ · id `500001` · element Wind · tier 3 · race Unique, Beast · role Attack

> Schnelf are Kibo that move in packs. They have sturdy builds and are adept at concealing their presence. Only those who become the "head of the family" earn the right to lead other Schnelf.

[← index](../README.md) · [Kibo Arena version](../arena/Schnelf.md)

## Special Skill

### Swiftwind Blade — Special Skill

id `50000102` · JP 瞬風の刃 · internal 迅风刃 · element Wind

Fires 3 Wind Blades that continually attack enemies, dealing Wind DMG.

> Swings its tail to fire 3 Spiral Wind Blades at the same enemy. Deals {0} of ATK as Wind DMG per 1 blade every 0.5s for 3s.

| Lv | {0} |
|---|---|
| 1 | 58.2% |
| 2 | 69.8% |
| 3 | 87.3% |
| 4 | 104.7% |
| 5 | 116.3% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `300032005` | Damage | 回旋 (迅狼扫尾3500) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1370\|2#0\|7#10000` | `1#1920\|2#0\|7#10000` | `1#2470\|2#0\|7#10000` | `1#3020\|2#0\|7#10000` | `1#3570\|2#0\|7#10000` |
| `500001032` | Damage | 迅狼-专属2-狼之风刃 (伤害基板) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5820\|2#0\|7#10000` | `1#6980\|2#0\|7#10000` | `1#8730\|2#0\|7#10000` | `1#10470\|2#0\|7#10000` | `1#11630\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Wind Blade — Skill

id `504001` · JP 風刃 · internal 风刃 · element Wind

Fires a wind blade at the target, dealing Wind DMG.

> Fires a Wind Blade at enemies, dealing {0} of ATK as Wind DMG to enemies hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 43.7% | 0% | 0% |
| 2 | 52.4% | 0% | 0% |
| 3 | 65.6% | 0% | 0% |
| 4 | 78.7% | 0% | 0% |
| 5 | 87.4% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701302` | Damage | 【正式】风刃-伤害 (35%-风属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#4370\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` | `1#6560\|2#0\|3#0\|7#10000` | `1#7870\|2#0\|3#0\|7#10000` | `1#8740\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Gale Charge — Skill

id `504004` · JP 烈風の突撃 · internal 狂风冲击 · element Wind

Charges forward, dealing Wind DMG to enemies in its path.

> Charges forward, dealing total {0} of ATK as Wind DMG to enemies in its path.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 174.9% | 0% | 0% |
| 2 | 209.7% | 0% | 0% |
| 3 | 262.2% | 0% | 0% |
| 4 | 314.7% | 0% | 0% |
| 5 | 349.5% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701305` | Damage | 【正式】狂风冲击-伤害 (35%-风属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5830\|2#0\|3#0\|7#10000` | `1#6990\|2#0\|3#0\|7#10000` | `1#8740\|2#0\|3#0\|7#10000` | `1#10490\|2#0\|3#0\|7#10000` | `1#11650\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Schnelf's Bite — Co-op Attack

id `50000112` · JP シュネルフの噛みつき · internal 迅狼咬 · element Wind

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
| `500001017` | Damage | 宠物迅狼合击技能（击破break）子弹 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 侧步-后撤 — slot 401

id `620001` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 15 s

### 侧步-左移 — slot 402

id `620002` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 15 s

### 侧步-右移 — slot 403

id `620003` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 15 s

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

id `50000103`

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
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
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
