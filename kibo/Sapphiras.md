# Sapphiras

JP サピーラス · id `500714` · element Ice, Earth · tier 4 · race Unique, Beast · role Support

> Sapphiras prefers to dig ore. With his front paw paw paws, he can detect underground minerals through rock layers and explores new veins on his own. He possesses an incredible intuition to spot fragile rock structures and often finds veins more quickly than human miners. He has already mastered basic rotational mining techniques. He rounds his body into a spherical shape, spins at high speed, crushes ore across the rock wall, and obtains fragments from it.

[← index](../README.md) · [Kibo Arena version](../arena/Sapphiras.md)

## Special Skill

### A rotation of Sapphiras — Special Skill

id `50071401` · JP サピーラスの回旋 · internal 蓝角旋转 · element Ice

Attacks enemies for Ice DMG and inflicts "Blue Crystal". "Blue Crystal": Reduces the target's ATK.

> Spins forward, attacking and releasing icicles. Deals up to {0} of ATK as Ice DMG to enemies hit. At the farthest point, unleashes a burst that deals {1} of ATK as Ice DMG. The icicles stay on the ground for 5s and deal {2} of ATK as Ice DMG per 1 icicle on hit, inflicting "Blue Crystal". "Blue Crystal": Reduces the target's ATK by {3}, plus {4} for every 100 base ATK of the inflicting Kibo, up to {5}, for 16s.

| Lv | {0} | {1} | {2} | {3} | {4} | {5} |
|---|---|---|---|---|---|---|
| 1 | 291.3% | 145.6% | 178% | 1.5% | 0.2% | 7.5% |
| 2 | 349.5% | 174.7% | 213.6% | 1.5% | 0.3% | 9% |
| 3 | 436.8% | 218.4% | 266.9% | 1.5% | 0.4% | 11.3% |
| 4 | 524.1% | 262.1% | 320.3% | 1.5% | 0.5% | 13.5% |
| 5 | 582.3% | 291.2% | 355.9% | 1.5% | 0.5% | 15% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500714000` | Damage | 【正式】蓝角刺冲撞-伤害 | n/a | combineType Cover, elementType DamageElement | `1#9710\|2#0` | `1#11650\|2#0` | `1#14560\|2#0` | `1#17470\|2#0` | `1#19410\|2#0` |
| `500714001` | Damage | 【正式】蓝角刺冲撞-爆伤害 | n/a | combineType Cover, elementType DamageElement | `1#14560\|2#0` | `1#17470\|2#0` | `1#21840\|2#0` | `1#26210\|2#0` | `1#29120\|2#0` |
| `500714005` | Damage | 【正式】蓝角刺尖刺发射-伤害 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#17800\|2#0` | `1#21360\|2#0` | `1#26690\|2#0` | `1#32030\|2#0` | `1#35590\|2#0` |
| `500714006` | ChangeProperty | 【正式】蓝角刺降低目标攻击力debuff | 10 s | combineType Cover, attributeID ATK, calculateType Percentage, elementType ChangePropertyElement | `1#-2308\|2#-750\|7#10000\|8#-150` | `1#-2885\|2#-900\|7#10000\|8#-150` | `1#-3769\|2#-1130\|7#10000\|8#-150` | `1#-4615\|2#-1350\|7#10000\|8#-150` | `1#-5192\|2#-1500\|7#10000\|8#-150` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Ice Pillar Trap — Skill

id `503081` · JP 氷柱トラップ · internal 冰刺陷阱 · element Ice

Suspends several small icicles around the enemy. They linger briefly and deal Ice DMG on hit.

> Suspends 3 small icicles around enemies. They linger briefly and deal {0} of ATK as Ice DMG per 1 icicle that hits.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 26.2% | 0% | 0% |
| 2 | 31.5% | 0% | 0% |
| 3 | 39.3% | 0% | 0% |
| 4 | 47.2% | 0% | 0% |
| 5 | 52.4% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50308101` | Damage | 【正式】冰刺陷阱-伤害 (12%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4720\|2#0\|3#0\|7#10000` | `1#5240\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Giant Snowball — Skill

id `503042` · JP 大雪玉 · internal 大雪球 · element Ice

Launches 1 Giant Snowball at the enemy. It rolls straight along the ground and grows larger, dealing Ice DMG to enemies in the area on impact.

> Fires 1 large snowball at enemies. It grows as it rolls straight ahead. On hit, deals up to {0} of ATK as Ice DMG to enemies in range.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 42% | 0% | 0% |
| 2 | 50.3% | 0% | 0% |
| 3 | 62.9% | 0% | 0% |
| 4 | 75.5% | 0% | 0% |
| 5 | 83.9% | 0% | 0% |

**Cooldown in battle:** 8 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50304201` | Damage | 【正式】大雪球 弱引爆伤害 (15%) | n/a | combineType Cover, elementType DamageElement | `1#1050\|2#0\|3#0\|7#10000` | `1#1260\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` |
| `50304202` | Damage | 【正式】大雪球 强 引爆伤害 (25%) | n/a | combineType Cover, elementType DamageElement | `1#4200\|2#0\|3#0\|7#10000` | `1#5030\|2#0\|3#0\|7#10000` | `1#6290\|2#0\|3#0\|7#10000` | `1#7550\|2#0\|3#0\|7#10000` | `1#8390\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Sapphiras's Charge — Co-op Attack

id `50071403` · JP サピーラスの突撃 · internal 蓝角突击 · element Ice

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
| `500714002` | Damage | 【正式】蓝角刺（击破break）伤害 (10%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0` | `1#35160\|2#0` | `1#45200\|2#0` | `1#55250\|2#0` | `1#65290\|2#0` |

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

### 地-解密技能 — slot 507

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡-沟通-地 — slot 508

id `700104`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 宠物近战攻击通用瞬移技能 — slot 602

id `500101`

*No in-game name or description: the game has no player text for this skill.*

### 宠物通用瞬移技能-行为树黑板传送 — slot 604

id `500102`

*No in-game name or description: the game has no player text for this skill.*

## Helper skills

### 蓝角刺—瞬移 — helper (blink)

id `50071402`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Charge Crystal — Trait

id `5101304` · JP チャージ結晶 · internal 蓄能结晶

Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

> Each use of a Kibo Skill increases all allies' EX Power by 1.3% (max 10 stacks, lasts 30s).

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510130402` | ChangeProperty | 提高2.5%超限会心强度，最多提高25% | 30 s | maxCount -1, combineType Overlying, combineNumber 10, attributeID MASTERY, calculateType Percentage, exitBattleClear True, elementType ChangePropertyElement | `1#130\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Charge_Crystal.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Lively I](../factors/Lively_I.md) (`532071`)
- Innate factor pool: [Lively II](../factors/Lively_II.md) (`532072`)
- Innate factor pool: [Lively III](../factors/Lively_III.md) (`532073`)
- Innate factor pool: [Upbeat I](../factors/Upbeat_I.md) (`532080`)
- Innate factor pool: [Upbeat II](../factors/Upbeat_II.md) (`532081`)
- Innate factor pool: [Cheerleader I](../factors/Cheerleader_I.md) (`532083`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
