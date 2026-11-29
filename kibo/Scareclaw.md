# Scareclaw

JP スキャーク · id `500469` · element Earth · tier 4 · race Fantasy, Automaton · role Attack

> Scareclaw have hands made of twigs and little control over their bodies when young. As they flit through wheat fields, they look like scarecrows hopping about. From a distance, some people mistake them for the real thing. Get close and you'll see their faces: crooked brows and eyes that look stitched on, and a smile that never changes.

[← index](../README.md) · [Kibo Arena version](../arena/Scareclaw.md)

## Special Skill

### Spinning Scythe — Special Skill

id `50046903` · JP スピンサイス · internal 旋转镰刃 · element Earth

Deals Earth DMG to nearby enemies.

> Teleports into the air and brings down a scythe, dealing {0} of ATK as Earth DMG to enemies. Then spins into enemies, dealing up to {1} of ATK as Earth DMG.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 244.3% | 977.4% | 183.2% |
| 2 | 293.2% | 1172.8% | 219.9% |
| 3 | 366.5% | 1465.8% | 274.9% |
| 4 | 439.8% | 1759.1% | 329.8% |
| 5 | 488.6% | 1954.5% | 366.5% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500469008` | Damage | 挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#12220\|2#0\|7#10000` | `1#14660\|2#0\|7#10000` | `1#18320\|2#0\|7#10000` | `1#21990\|2#0\|7#10000` | `1#24430\|2#0\|7#10000` |
| `500469062` | Damage | 挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#24430\|2#0\|7#10000` | `1#29320\|2#0\|7#10000` | `1#36650\|2#0\|7#10000` | `1#43980\|2#0\|7#10000` | `1#48860\|2#0\|7#10000` |
| `500469072` | Damage | 挥砍伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#18320\|2#0\|7#10000` | `1#21990\|2#0\|7#10000` | `1#27490\|2#0\|7#10000` | `1#32980\|2#0\|7#10000` | `1#36650\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Multi Rock Pillar — Skill

id `506032` · JP 多重岩柱 · internal 多重地刺 · element Earth

Uses Rock Pillar Thrust 3 times in succession, dealing Earth DMG to enemies in range.

> Unleashes Rock Pillar Thrust under enemies 3 times in succession, each dealing {0} of ATK as Earth DMG to enemies in range per 1 thrust.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 17.5% | 0% | 0% |
| 2 | 21% | 0% | 0% |
| 3 | 26.2% | 0% | 0% |
| 4 | 31.5% | 0% | 0% |
| 5 | 35% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50603201` | Damage | 【正式】地刺L2-伤害 (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1750\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Stone-Piercing Slash — Skill

id `506002` · JP 石穿の斬撃 · internal 岩韧斩 · element Earth

Slashes forward, dealing Earth DMG to enemies in the area.

> Slashes ahead, dealing up to {0} of ATK as Earth DMG to enemies in a cone.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 39.3% | 0% | 0% |
| 2 | 47.1% | 0% | 0% |
| 3 | 59.1% | 0% | 0% |
| 4 | 70.8% | 0% | 0% |
| 5 | 78.6% | 0% | 0% |

**Cooldown in battle:** 5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50701358` | Damage | 【正式】岩韧斩-伤害 (35%-地属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1970\|2#0\|3#0\|7#10000` | `1#2360\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Scareclaw's Ambush — Co-op Attack

id `50046907` · JP スキャークの突襲 · internal 跳跳突袭 · element Earth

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
| `500469010` | Damage | 宠物迅狼合击技能（击破break）子弹 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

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

id `50046910`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Mind's Eye — Trait

id `5101316` · JP 心眼 · internal 心眼

Increases this Kibo's CRIT DMG by 22%.

> Increases this Kibo's CRIT DMG by 22%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510131601` | ChangeProperty | 心眼 (暴击伤害提高20%) | -0.001 s | maxCount -1, combineType Cover, attributeID CRI_DMG, calculateType Extra, elementType ChangePropertyElement | `1#2200\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Minds_Eye.md)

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
- Innate factor pool: [Fighting Spirit I](../factors/Fighting_Spirit_I.md) (`532041`)
- Innate factor pool: [Fighting Spirit II](../factors/Fighting_Spirit_II.md) (`532042`)
- Innate factor pool: [Fighting Spirit III](../factors/Fighting_Spirit_III.md) (`532043`)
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
