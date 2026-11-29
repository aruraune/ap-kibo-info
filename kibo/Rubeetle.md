# Rubeetle

JP ルビートル · id `500139` · element Fire Attribute, Earth · tier 4 · race Unique, Molt · role Support

> Rubeetle store Fire Star Vessel energy in gemstones, giving them a warm, prickly feel to the touch. They are highly sensitive to gemstones in ore veins. If you mine a vein and find holes in it, a Rubeetle almost certainly made them.

[← index](../README.md) · [Kibo Arena version](../arena/Rubeetle.md)

## Special Skill

### Red Crystal Shot — Special Skill

id `50013901` · JP 赤晶弾 · internal 赤晶飞射 · element Fire Attribute

Attacks enemies, dealing Fire DMG and increasing Fire allies' EX Power. Also grants all allies 1 Fire Mark.

> Throws 6 red crystal shards ahead, dealing {0} of ATK as Fire DMG to enemies per 1 shard. Also increases Fire allies' EX Power by {1} for 16s. The bonus increases by {2} per 1000 of this Kibo's base Max HP, up to {3}. Grants all allies 1 Fire Mark.

| Lv | {0} | {1} | {2} | {3} |
|---|---|---|---|---|
| 1 | 156.6% | 1.5% | 0.2% | 7.5% |
| 2 | 187.9% | 1.5% | 0.2% | 9% |
| 3 | 234.9% | 1.5% | 0.3% | 11.3% |
| 4 | 281.9% | 1.5% | 0.3% | 13.5% |
| 5 | 313.2% | 1.5% | 0.4% | 15% |

**Cooldown in battle:** 24 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `500139003` | ? | (no config asset) |  |  | `1#90\|2#0\|7#10000` | `1#110\|2#0\|7#10000` | `1#130\|2#0\|7#10000` | `1#140\|2#0\|7#10000` | `1#160\|2#0\|7#10000` |
| `500139007` | Damage | 赤晶甲-专属1-爆炸伤害 (35%) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#15660\|2#0\|7#10000` | `1#18790\|2#0\|7#10000` | `1#23490\|2#0\|7#10000` | `1#28190\|2#0\|7#10000` | `1#31320\|2#0\|7#10000` |
| `500139014` | ChangeProperty | 【正式】增加超限强度（百分比生命值） | 16 s | combineType Cover, attributeID MASTERY, calculateType Percentage, elementType ChangePropertyElement | `1#171\|2#750\|7#10000\|8#150` | `1#214\|2#900\|7#10000\|8#150` | `1#280\|2#1130\|7#10000\|8#150` | `1#343\|2#1350\|7#10000\|8#150` | `1#386\|2#1500\|7#10000\|8#150` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Skills

### Sweeping Flames — Skill

id `501041` · JP 火炎掃射 · internal 火焰扫射 · element Fire Attribute

Sweeps flames back and forth across a rectangular area ahead, dealing Fire DMG.

> Sweeps flames back and forth across a rectangular area ahead, dealing {0} of ATK as Fire DMG per 1 pass.

| Lv | {0} |
|---|---|
| 1 | 1.8% |
| 2 | 2.2% |
| 3 | 2.7% |
| 4 | 3.3% |
| 5 | 3.6% |

**Cooldown in battle:** 4 s

**Effect elements tuned for this skill** (`skillsub_ele_value` + element config; duration = the element's `time`, n/a = this element type has no duration field)

| element | type | developer name | duration | other fields | Lv1 values | Lv2 values | Lv3 values | Lv4 values | Lv5 values |
|---|---|---|---|---|---|---|---|---|---|
| `50104101` | Damage | 【正式】火焰吐息-基础伤害 (35%-火属性-物理) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#180\|2#0\|3#0\|7#10000` | `1#220\|2#0\|3#0\|7#10000` | `1#270\|2#0\|3#0\|7#10000` | `1#330\|2#0\|3#0\|7#10000` | `1#360\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

### Rockfall Rain — Skill

id `506022` · JP 落石の雨 · internal 落石雨 · element Earth

Summons 3 falling rocks above the target location, dealing Earth DMG to enemies.

> Summons 3 falling rocks above the target location, dealing {0} of ATK as Earth DMG to enemies in the area per 1 rock.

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
| `50602201` | Damage | 【正式】落石L2-伤害 (35%-地属性-魔法) | n/a | combineType Coexist, combineNumber -1, elementType DamageElement | `1#1750\|2#0\|3#0\|7#10000` | `1#2100\|2#0\|3#0\|7#10000` | `1#2620\|2#0\|3#0\|7#10000` | `1#3150\|2#0\|3#0\|7#10000` | `1#3500\|2#0\|3#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## Co-op Attack

### Rubeetle's Rush — Co-op Attack

id `50013904` · JP ルビートルの猛進 · internal 赤晶猛冲 · element Fire Attribute

Attacks the enemy, dealing heavy damage to its Posture Gauge.

> Rams enemies, dealing {0} of ATK as Fire DMG and heavy damage to their Posture Gauge.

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
| `500139001` | Damage | 宠物合击技能伤害 + 击破break条 (单次触发，对目标造成[类型]伤害) | n/a | combineType Cover, combineNumber -1, elementType DamageElement | `1#25110\|2#0\|7#10000` | `1#35160\|2#0\|7#10000` | `1#45200\|2#0\|7#10000` | `1#55250\|2#0\|7#10000` | `1#65290\|2#0\|7#10000` |

*values = `valueParam` from skillsub_ele_value (`key#value`), as stored.*

## World / fixed-slot skills

### 火-解密技能 — world skill: Attack

id `501101` · element Fire Attribute

*No in-game name or description: the game has no player text for this skill.*

Fire Puzzle Skill

**Cooldown in battle:** 4 s

### 关卡解密瞬移 — world skill: Support

id `50004505`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 0.01 s

### 关卡-沟通-火 — world skill: Mining

id `700101`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-开心-火 — world skill: Swift Step

id `700201`

*No in-game name or description: the game has no player text for this skill.*

**Cooldown in battle:** 2 s

### 关卡-伤心-火 — slot 506

id `700301`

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

### 宠物大招瞬移 — helper (blink)

id `50013903`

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
- Innate factor pool: [Frugal I](../factors/Frugal_I.md) (`532068`)
- Innate factor pool: [Frugal II](../factors/Frugal_II.md) (`532069`)
- Innate factor pool: [Frugal III](../factors/Frugal_III.md) (`532070`)
- Innate factor pool: [Unhurried I](../factors/Unhurried_I.md) (`532077`)
- Innate factor pool: [Unhurried II](../factors/Unhurried_II.md) (`532078`)
- Innate factor pool: [Unhurried III](../factors/Unhurried_III.md) (`532079`)
- Recommended: [Passionate I](../factors/Passionate_I.md) (`533043`)
- Recommended: [Passionate II](../factors/Passionate_II.md) (`533044`)
- Recommended: [Passionate III](../factors/Passionate_III.md) (`533045`)
- Recommended: [Composed I](../factors/Composed_I.md) (`533049`)
- Recommended: [Composed II](../factors/Composed_II.md) (`533050`)
- Recommended: [Composed III](../factors/Composed_III.md) (`533051`)
- Recommended: [Down-to-Earth I](../factors/Down-to-Earth_I.md) (`533061`)
- Recommended: [Down-to-Earth II](../factors/Down-to-Earth_II.md) (`533062`)
- Recommended: [Down-to-Earth III](../factors/Down-to-Earth_III.md) (`533063`)
- Recommended: [Hardy I](../factors/Hardy_I.md) (`533064`)
- Recommended: [Hardy II](../factors/Hardy_II.md) (`533065`)
- Recommended: [Hardy III](../factors/Hardy_III.md) (`533066`)
- Recommended: [Commanding I](../factors/Commanding_I.md) (`533013`)
- Recommended: [Commanding II](../factors/Commanding_II.md) (`533014`)
- Recommended: [Commanding III](../factors/Commanding_III.md) (`533015`)
- Recommended: [Diligent I](../factors/Diligent_I.md) (`533016`)
- Recommended: [Diligent II](../factors/Diligent_II.md) (`533017`)
- Recommended: [Diligent III](../factors/Diligent_III.md) (`533018`)
