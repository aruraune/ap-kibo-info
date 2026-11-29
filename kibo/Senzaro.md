# Senzaro

JP センザロ · id `500052` · element Earth · tier 4 · race Unique, Scale · role Support

> Senzaro have even harder horns and shells, which can withstand ordinary physical attacks and even some magic. This lets them survive in a range of harsh climates. True to their name, their sharp horns and hard claws pierce an enemy's defenses with ease.

[← index](../README.md) · [Kibo Arena version](../arena/Senzaro.md)

## Special Skill

### Armor-Piercing Charge — Special Skill

id `50005202` · JP 貫甲の突撃 · internal 穿甲突击 · element Earth

Attacks enemies for Earth DMG and increases all allies' DEF.

> Rams forward with its armored head, dealing {0} of ATK as Earth DMG to enemies ahead 4 times. Increases all allies' DEF by {1}, plus {2} for every 1000 base Max HP this Kibo has, up to {3}, for 16s.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 196% | 3.6% | 0.4% | 18% |
| 2 | 235.2% | 3.6% | 0.5% | 21.6% |
| 3 | 294% | 3.6% | 0.7% | 27% |
| 4 | 352.8% | 3.6% | 0.8% | 32.4% |
| 5 | 392% | 3.6% | 0.9% | 36% |

**Cooldown in battle:** 18 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500052010` | ChangeProperty | 【正式】穿甲蜥-对全队添加防御提升 (防御力提升，数值基于自身生命，持续16秒) | 16 s | combineType Cover, frequency 1, attributeID DEF, calculateType Percentage, elementType ChangePropertyElement | `1#411\|2#1800\|7#10000\|8#360` | `1#514\|2#2160\|7#10000\|8#360` | `1#669\|2#2700\|7#10000\|8#360` | `1#823\|2#3240\|7#10000\|8#360` | `1#926\|2#3600\|7#10000\|8#360` |
| `500052020` | Damage | 【正式】专属2-头甲猛击伤害 (70%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#19600\|2#0\|7#10000` | `1#23520\|2#0\|7#10000` | `1#29400\|2#0\|7#10000` | `1#35280\|2#0\|7#10000` | `1#39200\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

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

## Co-op Attack

### Senzaro's Charge — Co-op Attack

id `50005204` · JP センザロの突撃 · internal 穿甲冲击 · element Earth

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
| `500052040` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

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

id `50005203`

*No in-game name or description: the game has no player text for this skill.*

## Traits (fixed for this Kibo)

### Layered Shell — Trait

id `5101109` · JP 積層の角質 · internal 积层角质

While above 80% HP, reduces DMG Taken by 60%.

> While above 80% HP, reduces DMG Taken by 60%.

**Cooldown in battle:** none set (the table holds 200,000,000 ms, i.e. never recast)

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values |
|---|---|---|---|---|---|
| `510110901` | ChangeProperty | 积层角质 (生命值80%以上时，免伤增加200%。) | -0.001 s | maxCount -1, combineType Cover, attributeID SUFFER_DMGDOWN, calculateType Extra, checkType Away, elementType ChangePropertyElement | `1#6000\|2#0` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

[other Kibo with this trait](../traits/Layered_Shell.md)

## Factors listed for this Kibo

*From the `pet` table. Factors can also come from mutation; see [all factors](../factors/README.md).*

- Shiny factor pool: [Quick and Decisive](../factors/Quick_and_Decisive.md) (`533809`)
- Shiny factor pool: [Sharp Mind](../factors/Sharp_Mind.md) (`533817`)
- Shiny factor pool: [Restless](../factors/Restless.md) (`533823`)
- Shiny factor pool: [Lucky](../factors/Lucky.md) (`533824`)
- Shiny factor pool: [Exceptional](../factors/Exceptional.md) (`533825`)
- Innate factor pool: [Frugal I](../factors/Frugal_I.md) (`532068`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Innate factor pool: [Frugal III](../factors/Frugal_III.md) (`532070`)
- Innate factor pool: [Unhurried I](../factors/Unhurried_I.md) (`532077`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Innate factor pool: [Unhurried III](../factors/Unhurried_III.md) (`532079`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
