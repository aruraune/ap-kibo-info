# Maewolf

JP メーウルフ · id `500601` · element Earth · tier 4 · race Unique, Beast · role Attack

> Maewolf has fur long enough to cover its eyes and claws. It gives off such a dangerous aura that most Kibo are too afraid to approach. At night it reveals its true form: its long, silky fur stands on end, exposing a vicious glare and sharp claws. Its claw strikes are so devastating that anything it sets its sights on has little chance of survival. Curiously, for all its ferocity, Maewolf never attacks the Clodime that live nearby.

[← index](../README.md) · [Kibo Arena version](../arena/Maewolf.md)

## Special Skill

### Cross Assault — Special Skill

id `50060103` · JP クロスアサルト · internal 十字强袭 · element Earth

Attacks enemies for Earth DMG and inflicts "Laceration". Also grants all allies 1 Earth Mark. "Laceration": Deals Non-elemental DMG to the target every 1s.

> Whips up a cloud of dust and attacks enemies ahead for up to {0} of ATK as Earth DMG. Follows up with an ambush, dealing up to {1} of ATK as Earth DMG over consecutive hits and inflicting "Laceration". Also grants all allies 1 Earth Mark. "Laceration": Deals Non-elemental DMG equal to {2} of the inflicting Kibo's ATK every 1s (max 3 stacks, lasts 30s).

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 325.7% | 1302.9% | 2% |
| 2 | 390.9% | 1563.5% | 2% |
| 3 | 488.7% | 1954.8% | 2% |
| 4 | 586.4% | 2345.7% | 2% |
| 5 | 651.6% | 2606.3% | 2% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500601000` | Damage | 【正式】 专属1-扬沙伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8140\|2#0\|7#10000` | `1#9770\|2#0\|7#10000` | `1#12220\|2#0\|7#10000` | `1#14660\|2#0\|7#10000` | `1#16290\|2#0\|7#10000` |
| `500601001` | Damage | 【正式】 专属1-抓击1伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16290\|2#0\|7#10000` | `1#19550\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` | `1#29320\|2#0\|7#10000` | `1#32580\|2#0\|7#10000` |
| `500601002` | Damage | 【正式】 专属1-抓击2高击飞 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#40720\|2#0\|7#10000` | `1#48860\|2#0\|7#10000` | `1#61080\|2#0\|7#10000` | `1#73300\|2#0\|7#10000` | `1#81440\|2#0\|7#10000` |
| `500601003` | Damage | 【正式】 专属1-抓击2击飞 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#10860\|2#0\|7#10000` | `1#13030\|2#0\|7#10000` | `1#16290\|2#0\|7#10000` | `1#19550\|2#0\|7#10000` | `1#21720\|2#0\|7#10000` |
| `500601005` | Damage | 【正式】 专属1-扬沙伤害-击飞 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#16290\|2#0\|7#10000` | `1#19550\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` | `1#29320\|2#0\|7#10000` | `1#32580\|2#0\|7#10000` |
| `500601006` | Damage | 【正式】 专属1-吼叫伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#8140\|2#0\|7#10000` | `1#9770\|2#0\|7#10000` | `1#12220\|2#0\|7#10000` | `1#14660\|2#0\|7#10000` | `1#16290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Rock Slab Combo — Skill

id `506083` · JP 岩板連撃 · internal 岩板连环 · element Earth

Repeatedly summons slabs of rock that crush enemies from both sides, dealing Earth DMG on hit.

> Summons rock slabs from the ground to either side of enemies 2 times in succession, slamming them together for up to {0} of ATK as Earth DMG on hit. Then drops a rock slab from above, dealing {1} of ATK as Earth DMG to enemies in range.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 51.2% | 34.1% | 0% |
| 2 | 61.4% | 40.9% | 0% |
| 3 | 76.6% | 51.1% | 0% |
| 4 | 92% | 61.4% | 0% |
| 5 | 102.2% | 68.2% | 0% |

**Cooldown in battle:** 17 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50608303` | Damage | 【正式】石板L3-巴掌伤害（宠物） (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#3410\|2#10000\|3#0\|7#10000` | `1#4090\|2#10000\|3#0\|7#10000` | `1#5110\|2#10000\|3#0\|7#10000` | `1#6140\|2#10000\|3#0\|7#10000` | `1#6820\|2#10000\|3#0\|7#10000` |
| `50608304` | Damage | 【正式】石板L3-夹击伤害（宠物） (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2560\|2#10000\|3#0\|7#10000` | `1#3070\|2#10000\|3#0\|7#10000` | `1#3830\|2#10000\|3#0\|7#10000` | `1#4600\|2#10000\|3#0\|7#10000` | `1#5110\|2#10000\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Stone Throw — Skill

id `506051` · JP 投石 · internal 投石 · element Earth

Throws floating rocks, dealing Earth DMG to enemies hit.

> Throws 1 floating rock at enemies, dealing {0} of ATK as Earth DMG on hit.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 21.9% | 0% | 0% |
| 2 | 26.2% | 0% | 0% |
| 3 | 32.8% | 0% | 0% |
| 4 | 39.3% | 0% | 0% |
| 5 | 43.7% | 0% | 0% |

**Cooldown in battle:** 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50605101` | Damage | 【正式】L1投石-伤害 (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#2190\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3280\|2#0\|3#0\|7#10000` | `1#3930\|2#0\|3#0\|7#10000` | `1#4370\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Maewolf's Fierce Strike — Co-op Attack

id `50060101` · JP メーウルフの猛撃 · internal 悍狼猛击 · element Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Attacks the enemy, dealing {0} of ATK as Earth DMG and heavy damage to its Posture Gauge.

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
| `500601004` | Damage | 【正式】宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 地-解密技能 — world skill: Attack

id `506191` · element Earth

*No in-game name or description: the game has no player text for this skill.*

Earth Puzzle Skill

> Earth Puzzle Skill

**Cooldown in battle:** 2.5 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-地 — world skill: Mining

id `700104`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-地 — world skill: Swift Step

id `700204`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-地 — slot 506

id `700304`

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

id `50060102`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Rending Claws — Trait

id `5101204` · JP 引き裂きの爪 · internal 撕裂之爪

When this Kibo's attack hits an enemy, has a 20% chance to deal additional Non-elemental DMG equal to 46% of ATK.

> When this Kibo's attack hits an enemy, has a 20% chance to deal additional Non-elemental DMG equal to 46% of ATK.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510120402` | Damage | 20%概率额外造成10%攻击力的无属性伤害 | n/a | combineType Cover, elementType DamageElement | `1#4600\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Rending_Claws.md)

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
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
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
