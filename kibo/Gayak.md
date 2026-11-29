# Gayak

JP ガヤック · id `500134` · element Earth · tier 3 · race Unique, Beast · role Support

Variant name: Variant Gayak

> A large herbivorous Kibo found in many habitats. Gayak are docile but have enormous appetites. They're as strong as they look and fairly easy to tame, provided you can afford to feed one...

[← index](../README.md) · [Kibo Arena version](../arena/Gayak.md)

## Special Skill

### Protective Field — Special Skill

id `50013402` · JP 守護の領域 · internal 援护之域 · element Earth

Creates a field that increases DEF for allies in range. Grants all allies 1 Earth Mark.

> Creates a support field around itself that increases nearby allies' DEF by {0}, plus {1} for every 100 base DEF this Kibo has, up to {2}, for 15s. Also grants all allies 1 Earth Mark.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 3.6% | 1.8% | 18% |
| 2 | 3.6% | 2.3% | 21.6% |
| 3 | 3.6% | 2.9% | 27% |
| 4 | 3.6% | 3.6% | 32.4% |
| 5 | 3.6% | 4.1% | 36% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500134003` | ChangeProperty | 【正式】加杜-对全队添加防御提升 (防御力提升，数值基于自身防御力，持续15秒) | 15 s | combineType Block, combineNumber -1, frequency 3, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#18000\|2#1800\|7#10000\|8#360` | `1#22500\|2#2160\|7#10000\|8#360` | `1#29250\|2#2700\|7#10000\|8#360` | `1#36000\|2#3240\|7#10000\|8#360` | `1#40500\|2#3600\|7#10000\|8#360` |
| `500134008` | ChangeProperty | 加杜-专属2-援护之域 (减伤) | 0.5 s | combineType Cover, combineNumber -1, attributeID SUFFER_DMGDOWN, calculateType Extra, elementType ChangePropertyElement | `1#2400\|2#0\|7#10000` | `1#2880\|2#0\|7#10000` | `1#3600\|2#0\|7#10000` | `1#4320\|2#0\|7#10000` | `1#4800\|2#0\|7#10000` |
| `500134010` | Shield | 护盾 (5%最大生命值) | n/a | combineType Coexist, combineNumber -1, elementType ShieldElement | `1#160\|2#10000\|7#10000` | `1#190\|2#10000\|7#10000` | `1#210\|2#10000\|7#10000` | `1#240\|2#10000\|7#10000` | `1#270\|2#10000\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Repeated Stone Throw — Skill

id `506052` · JP 連続投石 · internal 连续投石 · element Earth

Throws 3 floating rocks in succession, dealing Earth DMG to enemies hit.

> Throws 3 floating rocks at enemies in succession, dealing {0} of ATK as Earth DMG per 1 rock.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 10.5% | 0% | 0% |
| 2 | 12.6% | 0% | 0% |
| 3 | 15.7% | 0% | 0% |
| 4 | 18.9% | 0% | 0% |
| 5 | 21% | 0% | 0% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50605201` | Damage | 【正式】L2投石-伤害 (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1050\|2#0\|3#0\|7#10000` | `1#1260\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1890\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Multiple Ground Shakes — Skill

id `506062` · JP 多重地揺らし · internal 多重地震 · element Earth

Generates waves to build up power, then releases a series of shockwaves that hit enemies in the area 6 times for Earth DMG.

> Creates a wave of stored energy at the target location. After a brief warning, releases shockwaves centered on self. Each shockwave is larger than the last and deals {0} of ATK as Earth DMG to enemies in range per 1 shockwave. Total Earth DMG is capped at {1} of ATK.

| Lv | {0} | {1} | {2} |
|---|---|---|---|
| 1 | 8.7% | 52.2% | 0% |
| 2 | 10.5% | 63% | 0% |
| 3 | 13.1% | 78.6% | 0% |
| 4 | 15.7% | 94.2% | 0% |
| 5 | 17.5% | 105% | 0% |

**Cooldown in battle:** 10 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50606201` | Damage | 【正式】地震L2-下砸伤害 (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#870\|2#0\|3#0\|7#10000` | `1#1050\|2#0\|3#0\|7#10000` | `1#1310\|2#0\|3#0\|7#10000` | `1#1570\|2#0\|3#0\|7#10000` | `1#1750\|2#0\|3#0\|7#10000` |
| `50606202` | Damage | 【正式】地震L2-扩散波伤害 (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#680\|2#0\|3#0\|7#10000` | `1#820\|2#0\|3#0\|7#10000` | `1#1020\|2#0\|3#0\|7#10000` | `1#1230\|2#0\|3#0\|7#10000` | `1#1360\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Gayak's Charge — Co-op Attack

id `50013404` · JP ガヤックの突進 · internal 加杜冲撞 · element Earth

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Earth DMG and heavy damage to their Posture Gauge.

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
| `500134009` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Mounted Skill

### Earth-Shaking Stomp — Mounted Skill

id `50013407` · JP 地揺れの踏みつけ · internal 加杜-坐骑技能 · element Earth

Stomps the ground, dealing up to {0} of ATK as Earth DMG to nearby enemies. Deals 1800 DMG to trees.

> Stomps the ground, dealing up to {0} of ATK as Earth DMG to nearby enemies. Deals 1800 DMG to trees.

| Lv | {0} |
|---|---|
| 1 | 152.7% |

**Cooldown in battle:** 5 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `500134011` | Damage | 【正式】加杜坐骑技能伤害-对采集物 | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1800\|2#0\|7#10000` |
| `500134016` | Damage | 【正式】加杜-坐骑技能 对敌人伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#15270\|2#0\|7#10000` |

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

id `50013403`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Thick Fur — Trait

id `5101105` · JP 厚い毛皮 · internal 厚实毛发

This Kibo takes 6% more Fire and Lightning DMG and 20% less DMG from other elements.

> This Kibo takes 6% more Fire and Lightning DMG and 20% less DMG from other elements.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510110501` | ChangeProperty | 火属性受伤增加30% (火属性受伤增加30%) | -0.001 s | maxCount -1, combineType Cover, attributeID FIRE_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-600\|2#0` |
| `510110502` | ChangeProperty | 雷属性受伤增加30% | -0.001 s | maxCount -1, combineType Cover, attributeID ELEC_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#-600\|2#0` |
| `510110503` | ChangeProperty | 其他伤害减免增加20%-风 | -0.001 s | maxCount -1, combineType Cover, attributeID WIND_DEFENSE, calculateType Extra, elementType ChangePropertyElement | `1#2000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Thick_Fur.md)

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
- Innate factor pool: [Upbeat III](../factors/Upbeat_III.md) (`532082`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Diligent I](../factors/Diligent_I.md) (`533016`)
- Recommended: [Diligent II](../factors/Diligent_II.md) (`533017`)
- Recommended: [Diligent III](../factors/Diligent_III.md) (`533018`)
