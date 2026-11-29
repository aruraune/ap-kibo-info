# Teaga

JP ティーガ · id `500255` · element Ice · tier 5 · race Unique, Beast · role Attack

> Teaga grow sharp fangs, and faint magic concentrates at the tail to form a pointed icicle. Gray-blue markings fleck their white fur, and their bodies grow slimmer and more supple. Their claws and other parts are still developing, but they already show great agility and hunting skill.

[← index](../README.md) · [Kibo Arena version](../arena/Teaga.md)

## Special Skill

### Ice Fang Assault — Special Skill

id `50025501` · JP 氷牙の爆襲 · internal 冰牙爆袭 · element Ice

Increases this Kibo's CRIT Rate and repeatedly attacks enemies, dealing Ice DMG.

> Gains "CRIT Rate Up (S)", increasing own CRIT Rate by {0} for 16s. Also deals up to {1} of ATK as Ice DMG to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 2.5% | 850% | 3.3% |
| 2 | 2.5% | 1020% | 3.3% |
| 3 | 2.5% | 1275% | 3.3% |
| 4 | 2.5% | 1530% | 3.3% |
| 5 | 2.5% | 1700% | 3.3% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500255000` | Damage | 【正式】专属—尖牙虎甩尾 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#10200\|2#0` | `1#12240\|2#0` | `1#15300\|2#0` | `1#18360\|2#0` | `1#20400\|2#0` |
| `500255002` | Damage | 【正式】专属—利牙虎咬击 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#10200\|2#0` | `1#12240\|2#0` | `1#15300\|2#0` | `1#18360\|2#0` | `1#20400\|2#0` |
| `500255004` | Damage | 【正式】专属—利牙虎冰爆 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#6800\|2#0` | `1#8160\|2#0` | `1#10200\|2#0` | `1#12240\|2#0` | `1#13600\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Ice Blade Slash — Skill

id `503008` · JP 氷刃斬り · internal 冰刃斩 · element Ice

Slashes ahead, dealing Ice DMG to enemies in range.

> Slashes forward, dealing {0} of ATK as Ice DMG to enemies in the area 3 times.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 13.1% | 0% | 0% |
| 2 | 15.7% | 0% | 0% |
| 3 | 19.7% | 0% | 0% |
| 4 | 23.6% | 0% | 0% |
| 5 | 26.2% | 0% | 0% |

**Cooldown in battle:** 3 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701378` | Damage | 【正式】冰刃斩-伤害 (35%-冰属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Snow Breath — Skill

id `503072` · JP スノーブレス · internal 冰雪喷吐 · element Ice

Breathes icy mist at enemies, dealing Ice DMG on hit.

> Breathes a narrow stream of icy mist at enemies, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 91.7% | 0% | 0% |
| 2 | 109.9% | 0% | 0% |
| 3 | 137.9% | 0% | 0% |
| 4 | 165.2% | 0% | 0% |
| 5 | 183.4% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50307201` | Damage | 【正式】冰霜吐息-多hit (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Teaga's Bite — Co-op Attack

id `50025503` · JP ティーガの噛みつき · internal 尖牙击 · element Ice

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks enemies, dealing {0} of ATK as Ice DMG and heavy damage to their Posture Gauge.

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
| `500255003` | Damage | 【正式】专属—尖牙虎击破 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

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

id `50025502`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Wild Fangs — Trait

id `5101211` · JP 野生の牙 · internal 獠牙

Increases CRIT DMG by 32% when dealing DMG to Broken enemies.

> Increases CRIT DMG by 32% when dealing DMG to Broken enemies.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510121101` | ChangeProperty | 攻击Break敌人时，暴伤提高20% | -0.001 s | maxCount -1, combineType Cover, frequency -1, frequencyType CauseDmgCount, attributeID CRI_DMG, calculateType Extra, checkType OnCalculateDamage, elementType ChangePropertyElement | `1#3200\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Wild_Fangs.md)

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
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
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
