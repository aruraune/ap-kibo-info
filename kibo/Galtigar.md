# Galtigar

JP ガルティガー · id `500256` · element Ice · tier 5 · race Unique, Beast · role Attack

> Galtigar take their name from their long, swordlike fangs. Their razor-sharp claws are retractable, and sturdy bone armor around their forelegs and necks lets them attack and defend at once. Fierce and territorial, they attack enemies without hesitation.

[← index](../README.md) · [Kibo Arena version](../arena/Galtigar.md)

## Special Skill

### Ice Fang Sweep — Special Skill

id `50025601` · JP 氷牙のなぎ払い · internal 冰牙横扫 · element Ice

Increases this Kibo's CRIT Rate and repeatedly attacks enemies, dealing Ice DMG.

> Gains "CRIT Rate Up (S)", increasing own CRIT Rate by {0} for 16s. Also deals up to {1} of ATK as Ice DMG to enemies.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 2.5% | 1133.8% | 3.3% |
| 2 | 2.5% | 1360.2% | 3.3% |
| 3 | 2.5% | 1699.8% | 3.3% |
| 4 | 2.5% | 2040% | 3.3% |
| 5 | 2.5% | 2266.8% | 3.3% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500256000` | Damage | 【正式】专属—利牙虎斩击（右1） (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8500\|2#0` | `1#10200\|2#0` | `1#12750\|2#0` | `1#15300\|2#0` | `1#17000\|2#0` |
| `500256002` | Damage | 【正式】专属—利牙虎斩击（左2） (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#11340\|2#0` | `1#13600\|2#0` | `1#17000\|2#0` | `1#20400\|2#0` | `1#22670\|2#0` |
| `500256005` | Damage | 【正式】专属—利牙虎冰牙 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#14170\|2#0` | `1#17000\|2#0` | `1#21250\|2#0` | `1#25500\|2#0` | `1#28340\|2#0` |
| `500256006` | Damage | 【正式】专属—利牙虎冰面破碎 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#7560\|2#0` | `1#9070\|2#0` | `1#11330\|2#0` | `1#13600\|2#0` | `1#15110\|2#0` |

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

### Ice Spike Strike — Skill

id `503053` · JP 氷棘の一撃 · internal 冰棘冲击 · element Ice

Creates a line of ice spikes toward the enemy, dealing Ice DMG on hit.

> Creates a line of ice spikes toward the enemy, dealing up to {0} Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 85.3% | 0% | 0% |
| 2 | 102.2% | 0% | 0% |
| 3 | 127.7% | 0% | 0% |
| 4 | 153.5% | 0% | 0% |
| 5 | 170.4% | 0% | 0% |

**Cooldown in battle:** 16 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50305301` | Damage | 【正式】冰刺路径-生成时多hit伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1140\|2#0\|3#0\|7#10000` | `1#1360\|2#0\|3#0\|7#10000` | `1#1700\|2#0\|3#0\|7#10000` | `1#2050\|2#0\|3#0\|7#10000` | `1#2270\|2#0\|3#0\|7#10000` |
| `50305302` | Damage | 【白盒中】冰刺路径用-伤害-击飞 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#5110\|2#0\|3#0\|7#10000` | `1#6140\|2#0\|3#0\|7#10000` | `1#7670\|2#0\|3#0\|7#10000` | `1#9200\|2#0\|3#0\|7#10000` | `1#10230\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Galtigar's Bite — Co-op Attack

id `50025603` · JP ガルティガーの噛みつき · internal 利牙击 · element Ice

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
| `500256003` | Damage | 【正式】专属—利牙虎击破 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Leaping Ice Burst — Mounted Skill

id `50025605` · JP 氷爆跳躍撃 · internal 利牙虎-合击 · element Ice

Leaps forward and triggers an icy explosion on landing, freezing the ground and dealing up to {0} of ATK as Ice DMG to enemies.

> Leaps forward and triggers an icy explosion on landing, freezing the ground and dealing up to {0} of ATK as Ice DMG to enemies.

| Lv | {0} |
|---|---|
| 1 | 732.8% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500256011` | Damage | 【正式】专属—坐骑利牙虎冰牙 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#10990\|2#0` |
| `500256012` | Damage | 【正式】专属—坐骑利牙虎冰面破碎 (20%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#17100\|2#0` |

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

id `50025602`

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
