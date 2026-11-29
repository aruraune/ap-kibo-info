# Luporime

JP フィンヴォルフ · id `500022` · element Ice · tier 4 · race Unique, Beast · role Attack

> A Luporime's most striking feature is the winglike growth of icicles on its back. Unfussy by nature, it is well suited to life in a pack. By helping one another, Luporimes withstand harsh conditions, forming ranks to block the bitter wind and keep warm through winter.

[← index](../README.md) · [Kibo Arena version](../arena/Luporime.md)

## Special Skill

### Frost Blade — Special Skill

id `50002201` · JP フロストブレード · internal 霜刃横扫 · element Ice

Attacks enemies in front, dealing Ice DMG.

> Sweeps the area ahead, dealing up to {0} of ATK as Ice DMG to enemies.

| Lv | {0} | {1} |
|---|---|---|
| 1 | 1152.3% | 4% |
| 2 | 1382.7% | 4% |
| 3 | 1728.3% | 4% |
| 4 | 2074.2% | 4% |
| 5 | 2304.6% | 4% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `300082006` | Damage | 【宠物】冰刃犬 - 普攻 - 刃投掷 (35) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#38410\|2#0\|7#10000` | `1#46090\|2#0\|7#10000` | `1#57610\|2#0\|7#10000` | `1#69140\|2#0\|7#10000` | `1#76820\|2#0\|7#10000` |
| `500022061` | Damage | 霜刃狼-专属1-霜刃横扫伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#38410\|2#0\|7#10000` | `1#46090\|2#0\|7#10000` | `1#57610\|2#0\|7#10000` | `1#69140\|2#0\|7#10000` | `1#76820\|2#0\|7#10000` |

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

### Ice Pillar Rain — Skill

id `503093` · JP 氷柱の雨 · internal 冰锥雨 · element Ice

Creates a field of ice centered on enemies and continuously rains down ice pillars. Deals Ice DMG on hit.

> Creates a field of ice around the enemy, then rains down 12 small Ice Pillars inside it, dealing up to {0} of ATK as Ice DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 113.6% | 0% | 0% |
| 2 | 136.4% | 0% | 0% |
| 3 | 170.4% | 0% | 0% |
| 4 | 204.8% | 0% | 0% |
| 5 | 227.2% | 0% | 0% |

**Cooldown in battle:** 16 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50309301` | Damage | 【正式】暴风雪-子弹伤害-直击 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1700\|2#0\|3#0\|7#10000` | `1#2050\|2#0\|3#0\|7#10000` | `1#2560\|2#0\|3#0\|7#10000` | `1#3070\|2#0\|3#0\|7#10000` | `1#3410\|2#0\|3#0\|7#10000` |
| `50309302` | Damage | 【正式】暴风雪-子弹伤害-引爆 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1140\|2#0\|3#0\|7#10000` | `1#1360\|2#0\|3#0\|7#10000` | `1#1700\|2#0\|3#0\|7#10000` | `1#2050\|2#0\|3#0\|7#10000` | `1#2270\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Luporime's Slash — Co-op Attack

id `50002204` · JP フィンヴォルフの斬撃 · internal 霜刃斩击 · element Ice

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
| `500022055` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Luporime's Roar — Mounted Skill

id `50002209` · JP フィンヴォルフの咆哮 · internal 宠物坐骑技能 · element Ice

Roars upward, dealing up to {0} of ATK as Ice DMG to nearby enemies. Reduces their Movement Speed by 15% for 10s.

> Roars upward, dealing up to {0} of ATK as Ice DMG to nearby enemies. Reduces their Movement Speed by 15% for 10s.

| Lv | {0} |
|---|---|
| 1 | 366.8% |

**Cooldown in battle:** 12 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500022072` | Damage | 【坐骑】霜刃狼-吼叫伤害-首段 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#14660\|2#0\|7#10000` |
| `500022073` | Damage | 【坐骑】霜刃狼-吼叫伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3670\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 50002207 — slot 401

id `50002207`

*No in-game name or description: the game has no player text for this skill.*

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

id `50002203`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### First Strike Fang — Trait

id `5101306` · JP 先制の牙 · internal 先制之牙

After entering combat, increases DEF Penetration by 40% for 16s.

> After entering combat, increases DEF Penetration by 40% for 16s.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510130601` | ChangeProperty | 先制之牙 (对生命值高于70%的目标，防御穿透增加30%) | 16 s | maxCount -1, combineType Cover, attributeID PERPIERCING, calculateType Extra, elementType ChangePropertyElement | `1#4000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/First_Strike_Fang.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [All-Powerful](../factors/All-Powerful.md) (`533821`)
- Shiny factor pool: [Shrewd](../factors/Shrewd.md) (`533815`)
- Shiny factor pool: [Unorthodox](../factors/Unorthodox.md) (`533810`)
- Shiny factor pool: [Strong](../factors/Strong.md) (`533818`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Brave I](../factors/Brave_I.md) (`532038`)
- Innate factor pool: [Brave II](../factors/Brave_II.md) (`532039`)
- Innate factor pool: [Brave III](../factors/Brave_III.md) (`532040`)
- Innate factor pool: [Dauntless I](../factors/Dauntless_I.md) (`532047`)
- Innate factor pool: [Dauntless II](../factors/Dauntless_II.md) (`532048`)
- Innate factor pool: [Dauntless III](../factors/Dauntless_III.md) (`532049`)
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
